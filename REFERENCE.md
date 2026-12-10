# Reference

The Oracle building blocks this repo uses: what each one does, the DDL that
creates it here, and what to change to port it to another domain. Banking is
the demo; the shapes are the reusable part.

---

## 1. The AI Data Gateway

A separate Oracle AI Database attached alongside the production databases,
reaching into them over database links. AI features (NL2SQL, RAG, agents,
vector search) run on the gateway; the application keeps its connections to
production. Nothing is rehosted, no schema is rewritten, no data is copied.
Oracle's name for it is the **Live AI Hub**, formerly the AI Proxy Database.

It needs network reach to the production databases and a way to authenticate
to the model provider.

**To port it:** point the links at your databases and replace the `V_BNK_*`
views with views over your tables. Nothing else changes.

---

## 2. Federated views over `DB_LINK`

Oracle-to-Oracle links use a credential plus a connect string. Heterogeneous
targets (PostgreSQL, MySQL, SQL Server, MongoDB) go through Oracle-Managed
Heterogeneous Connectivity, selected by `gateway_params`.

```sql
BEGIN
  DBMS_CLOUD_ADMIN.CREATE_DATABASE_LINK(
    db_link_name    => 'PG_LINK',
    hostname        => 'databases01.db.vcn01.oraclevcn.com',
    port            => 5432,
    service_name    => 'postgres',
    credential_name => 'PG_CRED',
    gateway_params  => JSON_OBJECT('db_type' VALUE 'postgres'),
    ssl_server_cert_dn => NULL,
    directory_name  => NULL);
END;
/

CREATE OR REPLACE VIEW v_bnk_policies AS
  SELECT * FROM policies@PG_LINK WHERE ROWNUM >= 1;
```

Three rules, all easy to miss:

- **`hostname` must be DNS-resolvable from the ADB private endpoint.** An IP
  address is rejected. This repo passes the VCN-internal FQDN of the
  `databases` instance.
- **Wrap every link and credential in a DROP-if-exists guard.** A connection
  drop mid-changelog otherwise leaves a half-applied link, and the retry dies
  on `ORA-02011: duplicate database link name`.
- **End every view over a link in `WHERE ROWNUM >= 1`.** Without it, a query
  whose tables all sit behind one link is shipped to that site whole, and
  Select AI cannot run it (`ORA-16950`); every SQL tool call fails until the
  agent hits its iteration cap. Why, and the shapes that do not work:
  [`docs/run-team-failures.md`](docs/run-team-failures.md), mode 4.

Heterogeneous gateway limits:

- **MongoDB is not usable through the gateway.** Every collection reports
  `object not found`. Reproducer:
  [`docs/known-limitation-mongodb-federation.md`](docs/known-limitation-mongodb-federation.md).
- **PostgreSQL `text` arrives as Oracle `LONG`**, which cannot be filtered,
  joined or rendered as JSON. Declare long text `varchar(n)`.
- **The PostgreSQL gateway drops idle sessions after about 5 minutes.** Observed;
  the Oracle docs state no timeout. One transparent retry absorbs it.
- **Check the support matrix** before pinning target versions:

  ```sql
  SELECT database_type, database_version, gateway_param_name
  FROM   HETEROGENEOUS_CONNECTIVITY_INFO
  WHERE  database_type IN ('postgres','mongodb');
  ```

Full walkthrough: [`docs/federated-queries.md`](docs/federated-queries.md).

**To port it:** one link per production database, one view per table the AI
features should see. Keep the view names stable; they are the NL2SQL surface.

---

## 3. Select AI profiles (NL2SQL, RAG, chat)

A profile binds a model provider, a credential and the objects the model may
see. Three modes here: NL2SQL (scoped to views), RAG (scoped to a vector
index), chat (no datasource).

```sql
BEGIN
  DBMS_CLOUD_AI.CREATE_PROFILE(
    profile_name => 'BANKING_NL2SQL_TXN',
    attributes   => '{
      "provider": "oci",
      "credential_name": "OCI$RESOURCE_PRINCIPAL",
      "object_list": [
        {"owner": "ADMIN", "name": "V_BNK_CUSTOMERS"},
        {"owner": "ADMIN", "name": "V_BNK_TRANSACTIONS"}
      ],
      "region": "us-chicago-1",
      "oci_compartment_id": "<genai-compartment-ocid>",
      "model": "meta.llama-3.3-70b-instruct"
    }');
END;
/
```

**Pin `model`.** Without it the profile runs Select AI's default for the
provider (`meta.llama-3.3-70b-instruct` for OCI today), and a retirement can
change the model under a running deployment. `./manage.py status` lists each
pinned model's state and on-demand retirement date in the GenAI region, read
from the OCI API. `oci_apiformat` is only for dedicated AI clusters and model
OCIDs; on-demand models do not take it.

**Use `OCI$RESOURCE_PRINCIPAL` as the credential.** The database authenticates
to OCI as itself, so no key material is stored anywhere. Enable it once as
`ADMIN`:

```sql
BEGIN
  DBMS_CLOUD_ADMIN.ENABLE_RESOURCE_PRINCIPAL();
END;
/
```

It needs a dynamic group matching the database and a policy granting
`use generative-ai-family` (plus `read objects` on any bucket a vector index
reads). Terraform creates both here: [`DEPLOY.md`](DEPLOY.md), "Tenancy
permissions".

The profile also needs an outbound network ACL:

```sql
BEGIN
  DBMS_NETWORK_ACL_ADMIN.APPEND_HOST_ACE(
    host => '*.oci.oraclecloud.com',
    ace  => xs$ace_type(privilege_list => xs$name_list('http'),
                        principal_name  => 'ADMIN',
                        principal_type  => xs_acl.ptype_db));
END;
/
```

**Scoping is the design decision.** One profile per audience, each seeing only
the views that audience may query. That is what makes per-agent least
privilege possible below.

**To port it:** change `object_list` to your views and rename the profiles.
Table and column comments matter: the model reads them.

---

## 4. The Select AI Agent framework

Four objects, in order: **tools** wrap profiles, **agents** own a profile and a
role, **tasks** carry the instruction and name their tools, and a **team**
sequences agents onto tasks.

```sql
DBMS_CLOUD_AI_AGENT.CREATE_TOOL(
  tool_name  => 'TXN_SQL_TOOL',
  attributes => '{"tool_type":"SQL","tool_params":{"profile_name":"BANKING_NL2SQL_TXN"}}');

DBMS_CLOUD_AI_AGENT.CREATE_AGENT(
  agent_name => 'TRANSACTION_ANALYST',
  attributes => '{"profile_name":"BANKING_NL2SQL_TXN",
                  "role":"Retrieve concrete facts only. Do not interpret.",
                  "enable_human_tool":"false"}');

DBMS_CLOUD_AI_AGENT.CREATE_TASK(
  task_name  => 'PULL_TXN_FACTS',
  attributes => '{"instruction":"Retrieve facts for: {query}.",
                  "tools":["TXN_SQL_TOOL"]}');

DBMS_CLOUD_AI_AGENT.CREATE_TEAM(
  team_name  => 'BANKING_INVESTIGATION_TEAM',
  attributes => '{"agents":[{"name":"TRANSACTION_ANALYST","task":"PULL_TXN_FACTS"}],
                  "process":"sequential"}');
```

Contract details that cost time if learned late:

- `CREATE_TASK` accepts a **single** prior task name in `"input"`. Several, as
  a string or a JSON array, yield `ORA-20051: Invalid value for task object`
  (observed on 23.26.x; the docs say only "other tasks").
  In a sequential team each task already receives its predecessor's output.
- `RUN_TEAM` requires a conversation id created server-side with
  `DBMS_CLOUD_AI.CREATE_CONVERSATION`, by the same user. A client-invented id
  fails with `ORA-20050` (observed; the docs say a new id starts a new thread). See
  [`docs/run-team-failures.md`](docs/run-team-failures.md), mode 1.
- A SQL tool never raises. A failed query comes back as a successful tool
  result whose text starts `Sorry, unfortunately a valid SELECT statement
  could not be generated`, so the agent retries. After 20 tool calls (measured,
  undocumented) the task fails with `ORA-20053`; an agent that gives up earlier answers from the
  prompt alone and the run still reads `SUCCEEDED`. Read
  `USER_AI_AGENT_TOOL_HISTORY` before trusting a green run.
- Give each agent the narrowest profile that does its job. The profile's
  `object_list` is the agent's data boundary.

**To port it:** keep the four-object shape and the sequential process; swap
roles and instructions. "Gather facts, assess against policy, add context,
synthesise" generalises well beyond banking.

---

## 5. Vector RAG over documents

`CREATE_VECTOR_INDEX` ingests an Object Storage prefix, chunks it, embeds it
and exposes it to a RAG-mode profile. No separate vector database, no
embedding pipeline.

```sql
BEGIN
  DBMS_CLOUD_AI.CREATE_VECTOR_INDEX(
    index_name => 'BANKING_POLICY_INDEX',
    attributes => '{"vector_db_provider":"oracle",
                    "location":"https://objectstorage.<region>.oraclecloud.com/n/<ns>/b/<bucket>/o/",
                    "object_storage_credential_name":"OCI$RESOURCE_PRINCIPAL",
                    "profile_name":"BANKING_RAG",
                    "chunk_size":1500,
                    "chunk_overlap":300}');
END;
/
```

The index attaches to a profile via `"vector_index_name"`, and that profile is
wrapped in a `RAG`-type tool for an agent.

**To port it:** drop your policy or procedure documents in a bucket and point
`location` at it. Chunk 1500 with overlap 300 suits prose documents.

---

## 6. SQL Property Graph

Graph pattern matching in SQL over ordinary tables. No separate graph database,
no export step.

```sql
CREATE PROPERTY GRAPH banking_graph
  VERTEX TABLES (local_accounts KEY (account_id))
  EDGE TABLES (
    transaction_edges KEY (edge_id)
      SOURCE KEY (src_account_id) REFERENCES local_accounts (account_id)
      DESTINATION KEY (dst_account_id) REFERENCES local_accounts (account_id));

SELECT * FROM GRAPH_TABLE (banking_graph
  MATCH (a)-[t1]->(b)-[t2]->(c)-[t3]->(a)
  COLUMNS (a.account_id AS a_id, t1.amount AS amt));
```

Edge tables need source and destination key columns. The production table is a
V1 blockchain table, which cannot add columns, and no blockchain table allows
the `UPDATE` that would fill them, so the graph is built on a mirrored copy on
the gateway.

**To port it:** any domain with entities and transfers between them. Cycle,
fan-out and threshold-stacking are domain-independent fraud shapes.

---

## 7. Blockchain tables

A tamper-evident ledger table, hash-chained by the database. The application
reads it like any table; the chain columns are hidden.

```sql
CREATE BLOCKCHAIN TABLE transactions (...)
  NO DROP UNTIL 0 DAYS IDLE
  NO DELETE UNTIL 16 DAYS AFTER INSERT
  HASHING USING "SHA2_512" VERSION "v1";
```

Verify with `DBMS_BLOCKCHAIN_TABLE.VERIFY_ROWS` on the owning database, not
through a link.

Constraints: no `UPDATE`, `DELETE` or `TRUNCATE` in either version. A V1 table
(this one) cannot add or drop columns; a V2 table (`VERSION "v2"`, 23ai and
later) can, and a V1 table cannot be converted in place.

**To port it:** any append-only record of consequence: payments, audit events,
consent, chain of custody.
