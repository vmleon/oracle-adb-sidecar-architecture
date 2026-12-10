# Backlog

Unbuilt slices, each self-contained. Ordered by effort and blast radius, not
dependency.

---

## 1. Dashboard filter controls

The Fraud Dashboard has a date-range filter and a "loaded at" stamp. Remaining:

- Per-pattern threshold knobs in the UI, defaulted to the current SQL
  constants (fan-out ≥5, structuring ≥3 / ≥$25K, cycle min-amount $1000), as
  controller request params.
- More seed data so the filters have range:
  [`006-fraud-graph.yaml`](database/liquibase/adb/006-fraud-graph.yaml) gains
  more fan-out and structuring sources across days and weeks and a second
  cycle; [`003-banking-rich.yaml`](database/liquibase/oracle/003-banking-rich.yaml)
  gains cross-border `WIRE` rows over a wider date span.
- The same filter shell on the Risk Dashboard.

## 2. Support tickets through the gateway

Blocked on
[`docs/known-limitation-mongodb-federation.md`](docs/known-limitation-mongodb-federation.md).
If the MongoDB gateway starts resolving collections, three edits bring the
Customer Care agent fully online: uncomment the `V_BNK_SUPPORT_TICKETS`
changeset, add the view to the `BANKING_NL2SQL_CARE` `object_list`, and drop
the "unavailable" note from the agent role. The Mongo seed already carries the
documents.

## 3. Verify the heterogeneous connectivity support matrix

PostgreSQL 18 and MongoDB 8 are pinned without confirming they appear in the
matrix of the ADB release they land on. After a deploy, run on ADB:

```sql
SELECT database_type, database_version, gateway_param_name, gateway_param_description
FROM   HETEROGENEOUS_CONNECTIVITY_INFO
WHERE  database_type IN ('postgres','mongodb');
```

If a version is not covered, change the container tag in
`deploy/ansible/databases/roles/dbstack/templates/*.service.j2`.

## 4. Secrets in OCI Vault

Passwords live in the git-ignored `.env` and in `terraform.tfvars` (mode
`0600`). Vault removes the last plaintext secret from the working tree and
from cloud-init's `ansible_params.json`.

## 5. Harden the edge

- OCI Bastion sessions only, dropping the public IP from ops.
- TLS termination at the load balancer.

## 6. Apache Iceberg support

Iceberg querying is a Lakehouse-workload capability, and the ADB here is
`db_workload = "OLTP"` because Vector Search and Select AI work on OLTP. Three
paths:

- **Switch to Lakehouse** (`db_workload = "DW"`). One line; loses OLTP
  fast-path characteristics.
- **Add a second ADB** with `db_workload = "DW"` for Iceberg. Roughly doubles
  ADB cost.
- **Wait for Iceberg on OLTP.** No public roadmap commitment.

Either way, add changesets under `database/liquibase/adb/`
(`DBMS_CLOUD.CREATE_EXTERNAL_TABLE` against the catalog) and a frontend page.
References: [Workload Types](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/about-autonomous-database-workloads.html),
[Iceberg announcement](https://blogs.oracle.com/datawarehousing/post/iceberg-tables-autonomous-database).

## 7. Move the repo under the Oracle samples org

Target: `oracle-autonomous-database-samples/select-ai/ai-data-gateway`. The
transfer happens on GitHub; here, update any clone URL and decide whether the
current location is archived with a pointer or left as a frozen mirror.

## 8. Active Data Guard standby as the federation source

Stand up an ADG standby of the production Oracle and point `ORAFREE_LINK` in
[`002-db-links.yaml`](database/liquibase/adb/002-db-links.yaml) at the active
standby, so read-heavy demo traffic stays off the primary. Provision the
standby (module, networking, redo transport, broker), confirm `PG_LINK` is
unaffected, and validate that failover does not break the federated path.

## 9. Try `longtovarchar` on the PostgreSQL link

The Oracle-managed gateway accepts `longtovarchar=true` in `gateway_params`,
returning `LONG` columns as `VARCHAR2` of up to 32,767 bytes. If it works
through `PG_LINK`, the `text` to `varchar(1000)` change in
[`004-description-varchar.yaml`](database/liquibase/postgres/004-description-varchar.yaml)
becomes unnecessary and the gateway stops dictating the production schema.
