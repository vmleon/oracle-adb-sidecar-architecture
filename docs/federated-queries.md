# Federated queries

How the gateway reaches the production databases: one
`DBMS_CLOUD_ADMIN.CREATE_DATABASE_LINK` per engine and one view per table.
Classic `CREATE DATABASE LINK` is not the supported path on Autonomous Database.

The gateway is always the initiator and reaches the `databases` compute over
its private endpoint (`private_target => TRUE`). Credentials, links and the
`V_*` views are in
[`002-db-links.yaml`](../database/liquibase/adb/002-db-links.yaml); the
`V_BNK_*` views are in
[`004-banking-views-extended.yaml`](../database/liquibase/adb/004-banking-views-extended.yaml).

| View family                                        | Read by                                        |
| -------------------------------------------------- | ---------------------------------------------- |
| `V_ACCOUNTS`, `V_TRANSACTIONS`, `V_POLICIES`, `V_RULES` | The backend's federated cards on `/ai-data-gateway` |
| `V_BNK_*`                                          | Select AI profiles and the agent tools         |

## Two requirements

### `hostname` must be a DNS name

An IP literal is rejected:

```
ORA-20000: Invalid host name 10.0.3.231 specified
ORA-06512: at "C##CLOUD$SERVICE.DBMS_CLOUD_DBLINK_INTERNAL", ...
```

The Oracle docs state no such rule; this is the behaviour on 23.26.x. Pass the
VCN-internal FQDN,
`<hostname_label>.<subnet_dns_label>.<vcn_dns_label>.oraclevcn.com`. The
`databases` compute is created with `assign_private_dns_record = true`, so OCI
registers it in the VCN resolver. Terraform builds the name as
`databases_fqdn`, Ansible renders it into `liquibase.properties`, and Liquibase
substitutes `${databases_fqdn}` into every link.

### Views over links end in `WHERE ROWNUM >= 1`

Without it, a statement whose tables all sit behind one link is shipped to that
site whole, and Select AI cannot run it (`ORA-16950`). Why, and what else was
tried: [`run-team-failures.md`](run-team-failures.md), mode 4.

## Credentials

One per engine, created with `DBMS_CLOUD.CREATE_CREDENTIAL` and referenced by
name from the link.

```sql
BEGIN
  DBMS_CLOUD.CREATE_CREDENTIAL(
    credential_name => 'ORAFREE_CRED',
    username        => 'SYSTEM',
    password        => '&oracle_db_password.');
END;
/
```

## Oracle Database Free 26ai

Oracle to Oracle, no `gateway_params`.

```sql
BEGIN
  DBMS_CLOUD_ADMIN.CREATE_DATABASE_LINK(
    db_link_name    => 'ORAFREE_LINK',
    hostname        => '&databases_fqdn.',
    port            => 1521,
    service_name    => 'FREEPDB1',
    credential_name => 'ORAFREE_CRED',
    ssl_server_cert_dn => NULL,
    public_link     => FALSE,
    private_target  => TRUE);
END;
/

SELECT id, customer_name, balance FROM accounts@ORAFREE_LINK ORDER BY id;
```

- `service_name` is the PDB service (`FREEPDB1` on the Free image), not the CDB.
- Plain TCP on 1521. Oracle Database Free ships no TCPS switch; enabling it
  means `orapki` and `configTcps.sh` by hand inside the container.

## PostgreSQL 18

Through the Oracle-managed heterogeneous gateway, selected by `gateway_params`.

```sql
BEGIN
  DBMS_CLOUD_ADMIN.CREATE_DATABASE_LINK(
    db_link_name    => 'PG_LINK',
    hostname        => '&databases_fqdn.',
    port            => 5432,
    service_name    => 'postgres',
    credential_name => 'PG_CRED',
    gateway_params  => JSON_OBJECT('db_type' VALUE 'postgres'),
    public_link     => FALSE,
    private_target  => TRUE);
END;
/

SELECT "id", "name", "description" FROM "public"."policies"@PG_LINK ORDER BY "id";
```

Rules of the PostgreSQL gateway:

- **Quote identifiers.** PostgreSQL names are case-sensitive.
- **Always schema-qualify: `"public"."policies"`.** The ODBC driver probes an
  unqualified name as `<link user>.<table>`. PostgreSQL answers `relation
  "postgres.policies" does not exist` inside the driver's open transaction,
  which poisons the session: every later statement returns `current
  transaction is aborted` (`ORA-28500`). SQLcl sometimes masks it on the second
  query; a fresh JDBC connection fails every time.
- **Declare long text as `varchar(n)`, not `text`.** `text` arrives as Oracle
  `LONG`, which cannot be filtered, joined, passed to a function or rendered as
  JSON (`ORA-00997`, `ORA-00932`). `varchar(1000)` arrives as `VARCHAR2(1000)`.
  See [`004-description-varchar.yaml`](../database/liquibase/postgres/004-description-varchar.yaml).
  The docs also list a `longtovarchar=true` gateway parameter that returns
  `LONG` columns as `VARCHAR2`, untried here: [`BACKLOG.md`](../BACKLOG.md), item 10.
- **Query only.** Oracle: "updates are not supported" through Oracle-managed
  heterogeneous connectivity. No DML, no DDL.
- **The gateway drops idle workers after about 5 minutes.** Observed; the docs
  state no timeout. The first call after idling can fail with `ORA-28511`; the next
  succeeds. The backend retries once:
  [`run-team-failures.md`](run-team-failures.md), mode 2.
- `HETEROGENEOUS_CONNECTIVITY_INFO` lists the optional `gateway_params`
  sub-keys per `db_type`.

## MongoDB 8

Not usable through the gateway: every collection returns `object not found`,
whatever the link's `service_name`, the collection's database, or the MongoDB
version. Reproducer and server-side traces:
[`known-limitation-mongodb-federation.md`](known-limitation-mongodb-federation.md).
MongoDB stays connected directly by the application.

`MONGO_CRED` and `MONGO_LINK` are still created, so the path can be re-tested
against a later ADB release.

```sql
BEGIN
  DBMS_CLOUD_ADMIN.CREATE_DATABASE_LINK(
    db_link_name    => 'MONGO_LINK',
    hostname        => '&databases_fqdn.',
    port            => 27017,
    service_name    => 'banking',
    credential_name => 'MONGO_CRED',
    gateway_params  => JSON_OBJECT('db_type' VALUE 'mongodb'),
    public_link     => FALSE,
    private_target  => TRUE);
END;
/
```

The Oracle Database API for MongoDB is a different feature: it lets Mongo
clients talk to ADB, not ADB read a Mongo server.

## Networking

- The gateway's private endpoint sits in `db_subnet` (10.0.3.0/24), the same
  subnet as the `databases` compute, attached to `nsg_adb`.
- The private endpoint listens on 1522. The backend and ops reach it with the
  wallet over mTLS. `nsg_adb` allows 1522 inbound from `app_subnet` and
  `public_subnet` only.
- Egress toward 1521, 5432 and 27017 is allowed because `db_seclist` admits
  `db_subnet_cidr` as source for those ports.
- ADB egress IPs are not fixed. Do not pin remote firewalls to an IP.
- A public ADB endpoint would also need the `databases` compute exposed
  publicly. `private_target => TRUE` is the only path as wired.

## Gotchas

- `DBMS_CLOUD_ADMIN`, not `DBMS_CLOUD_LINK`. The latter does not exist.
- Links appear in `USER_DB_LINKS` and `DBA_DB_LINKS`.
- No `DBMS_HS_PASSTHROUGH` on the Oracle-managed gateway. Use regular SQL.
- ADB is `AL32UTF8`; PostgreSQL and MongoDB are UTF-8. Round-trips are clean,
  but fields wider than the gateway's text cap are truncated.
- A dropped JDBC session mid-Liquibase (`ORA-17008`) leaves a stale changelog
  lock. Recovery: [`troubleshooting.md`](troubleshooting.md), "Liquibase lock".

## References

- [DBMS_CLOUD_ADMIN subprograms](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/dbms-cloud-admin.html)
- [CREATE_DATABASE_LINK procedure](https://docs.oracle.com/en-us/iaas/autonomous-database/doc/ref-dbms_cloud_admin-create_database_link-procedure.html)
- [Oracle-managed heterogeneous connectivity](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/database-links-other-databases-oracle-managed.html)
- [DBMS_CLOUD.CREATE_CREDENTIAL](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/dbms-cloud-package-cred.html)
- [ADB private endpoints](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/private-endpoint-configure.html)
