# Design

Why the system is shaped the way it is. [`README.md`](README.md) says what it
is, [`DEPLOY.md`](DEPLOY.md) how to stand it up, [`REFERENCE.md`](REFERENCE.md)
how to port each capability.

---

## Architecture

```mermaid
flowchart TB
    internet([Internet])

    subgraph public [Public subnet 10.0.1.0/24]
        lb[Load Balancer<br/>flexible]
        ops[Ops<br/>bastion]
    end

    subgraph appnet [App subnet 10.0.2.0/24]
        frontend["Frontend · nginx + Angular 22<br/>/risk · /fraud · /app · /ai-data-gateway · /agents · /measurements"]
        backend[Backend<br/>Spring Boot 4.1 / Java 25]
    end

    subgraph dbnet [DB subnet 10.0.3.0/24 · production workload · simulated]
        subgraph databases [databases compute · podman]
            oracle[(Oracle DB Free 26ai<br/>stand-in for Oracle 19c<br/>:1521)]
            postgres[(Postgres 18<br/>:5432)]
            mongo[(Mongo 8<br/>:27017)]
        end
    end

    adb[(Autonomous AI Database 26ai<br/><b>AI Data Gateway</b> · Vector · Select AI Agent framework<br/>BANKING_INVESTIGATION_TEAM · BANKING_POLICY_INDEX<br/>query_measurements)]

    internet --> lb
    internet --> ops
    lb -->|/| frontend
    lb -->|/api/*<br/>/actuator/*| backend
    frontend -->|/api/*| backend
    backend -->|wallet| adb
    backend --> oracle
    backend --> postgres
    backend --> mongo
    adb -->|DB_LINK V_BNK_* views| oracle
    adb -->|DB_LINK V_BNK_* views| postgres
```

| Tier                            | Component                                 | Subnet                 | Notes                                                       |
| ------------------------------- | ----------------------------------------- | ---------------------- | ----------------------------------------------------------- |
| Frontend                        | Angular 22 served by nginx                | private (app)          | Reverse-proxies `/api/*` to the backend                     |
| Backend                         | Spring Boot 4.1 / Java 25                 | private (app)          | 4 datasource beans (3 JDBC + Mongo)                         |
| Production workload (simulated) | Podman containers on one compute (4 OCPU) | private (db)           | Oracle Database Free 26ai, PostgreSQL 18, MongoDB 8         |
| AI Data Gateway                 | Autonomous AI Database 26ai (OLTP, ECPU)  | private endpoint, mTLS | Vector, Hybrid Vector Index, Select AI Agent framework      |
| Ops                             | Bastion compute (1 OCPU)                  | public                 | OCI Bastion service enabled; runs Liquibase for all engines |
| Edge                            | Flexible Load Balancer                    | public                 | `/api*` to backend, default to frontend                     |

Oracle Database Free 26ai stands in for an Oracle 19c production database.
Oracle ships no free 19c binary, and the federated path is version-agnostic.

## Decisions

**Four compute tiers, not one host.** The demo shows a realistic private-subnet
topology with a bastion, and the `/measurements` comparison crosses a real
network hop.

**Cloud-init runs Ansible locally on each instance.** Each instance pulls its
artifact through a pre-authenticated request and runs its own playbook. No SSH
between instances, no control node, so tiers converge in parallel and a
failure stays in one tier.

**One bootstrap script, owned by systemd.** Every tier is one call of
`modules/tier`. The bootstrap in
[`bootstrap.tftpl`](deploy/terraform/modules/tier/userdata/bootstrap.tftpl)
installs itself as a unit with `Restart=on-failure`, so a dependency that
settles late (DNS, NAT, yum mirrors) costs one 60-second retry. The `.ok`
sentinel is written only after the playbook succeeds under `pipefail`.

**`deploy` re-runs what cloud-init already ran.** The ops instance is the only
host that reaches all four engines plus the ADB endpoint, so it owns Liquibase
and the Mongo seed. `./manage.py deploy` copies `database/` there and re-runs
the same playbook; `reset` is `deploy` with a confirmation.

**The backend runs as a service account.** The jar lives in `/opt/app`, owned
by the system user `app`, started by systemd with `java -jar` and
`Restart=on-failure`.

**All ADB DDL is idempotent.** Every credential, link, profile, agent and tool
sits in a DROP-if-exists guard, so a session dropped mid-changelog converges
on retry instead of failing on a duplicate. The ops playbook also releases a
stale `DATABASECHANGELOGLOCK` and retries.

**Views over links carry `WHERE ROWNUM >= 1`.** Select AI cannot run a fully
remote statement (`ORA-16950`). The predicate makes the view non-mergeable, so
each remote table is fetched alone and joined on the gateway. Why and what
else was tried: [`docs/run-team-failures.md`](docs/run-team-failures.md).

**The gateway authenticates as itself.** Select AI profiles and the vector
index use `OCI$RESOURCE_PRINCIPAL`, so no key material travels through
Terraform, cloud-init or Liquibase. Terraform creates the dynamic group and
policy in the tenancy root, the only compartment guaranteed to be an ancestor
of both the GenAI compartment and the RAG bucket. IAM accepts writes only in
the home region, so those two resources use a provider alias pinned to it
(`home_region`, detected by `setup`). The dynamic group matches the database by
OCID, so the grant cannot widen. Deployments without tenancy IAM rights set
`create_identity_resources = false` and hand the statements to an
administrator.

**Terraform stays on four providers.** `oci`, `archive` (artifact zips), `time`
(PAR expiry, ops settle window), `random` (name suffixes). The wallet is a
base64 output uploaded to Object Storage, never written to local disk.

**The fraud graph lives on the gateway.** Production `transactions` is a V1
blockchain table, which cannot gain columns, and no blockchain table allows the
`UPDATE` that would fill the source and destination key columns an edge table
needs. `local_accounts` is mirrored from `V_BNK_ACCOUNTS` at deploy
time and `transaction_edges` is seeded with synthetic, account-ID-faithful
patterns.

## Datasource layout

| Engine                      | Tables                                                          | Direct | Via gateway |
| --------------------------- | --------------------------------------------------------------- | ------ | ----------- |
| Oracle Database Free 26ai   | `customers`, `accounts`, `transactions`, `branches`             | yes    | yes         |
| PostgreSQL 18               | `policies`, `rules`                                             | yes    | yes         |
| MongoDB 8                   | `support_tickets`                                               | yes    | no          |
| Autonomous AI Database 26ai | `V_BNK_*`, `banking_graph`, `QUERY_MEASUREMENTS`, agent catalog | —      | —           |

MongoDB is direct only: the heterogeneous gateway returns `object not found`
for every collection
([`docs/known-limitation-mongodb-federation.md`](docs/known-limitation-mongodb-federation.md)).
The `V_BNK_SUPPORT_TICKETS` changeset and the Customer Care agent's access to
it ship commented out; [`BACKLOG.md`](BACKLOG.md) item 2 lists the edits that
switch them on.

## Operational constants

- **Boot volume on the databases compute is 200 GB**, shared by
  `/data/oracle`, `/data/postgres` and `/data/mongo`.
- **Container image tags** live in
  `deploy/ansible/databases/roles/dbstack/templates/*.service.j2`:
  `container-registry.oracle.com/database/free:latest`,
  `docker.io/library/postgres:18-alpine`, `docker.io/library/mongo:8`. Pin the
  Oracle one to `23.26.0.0` to stop `latest` drifting.
- **Artifact PARs expire after 7 days** (`artifacts_par_expiration_in_days`).
  Every object in the artifacts bucket is Terraform-managed; a manually
  uploaded object makes `destroy` fail with `BucketNotEmpty`.
- **Local backend development** uses `SPRING_PROFILES_ACTIVE=local` and
  `src/backend/src/main/resources/application-local.yaml`.
