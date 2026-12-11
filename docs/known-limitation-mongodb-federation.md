# MongoDB through the heterogeneous gateway: `object not found` for every collection

Any `SELECT ... FROM "<collection>"@MONGO_LINK` on Autonomous Database 26ai
fails, whatever the collection, its database, the link's `service_name` or the
MongoDB version. Credential and link creation succeed. Server-side tracing on
MongoDB shows the gateway's ODBC driver never issues a `listCollections` or
`find`: the failure happens inside the Oracle-managed gateway before any
catalog query reaches MongoDB.

```
ORA-28500: connection from ORACLE to a non-Oracle system returned this message:
[DataDirect][ODBC MongoDB driver][MongoDB]syntax error or access rule violation:
  object not found: support_tickets {42S22, NativeErr = -5501}
ORA-02063: preceding 2 lines from MONGO_LINK
```

Oracle Free 26ai and PostgreSQL 18 federation work end-to-end in the same
deployment. MongoDB stays connected directly by the application; the
`V_BNK_SUPPORT_TICKETS` changeset ships commented out and the Customer Care
agent reads customers only.

## Environment

| Component            | Value                                                                     |
| -------------------- | ------------------------------------------------------------------------- |
| Autonomous Database  | Oracle AI Database 26ai EE Release 23.26.2.1.0, private endpoint          |
| Gateway              | `pvtnlb.adbs-private.oraclevcn.com:1523`, `SERVICE_NAME=MONGODB` (from `ORA-28511`) |
| Driver               | DataDirect ODBC MongoDB driver                                            |
| MongoDB              | `mongo:8` and `mongo:7` official images, auth enabled, root user `admin`  |
| Placement            | Podman on Oracle Linux 9, same VCN and subnet as the ADB private endpoint |
| Liquibase            | 4.29.2, run from the ops bastion                                          |

## Reproducer

Create the credential and link. Both succeed and `USER_DB_LINKS` lists `MONGO_LINK`.

```sql
BEGIN
  DBMS_CLOUD.CREATE_CREDENTIAL(
    credential_name => 'MONGO_CRED',
    username        => 'admin',
    password        => '<root-password>');
END;
/

BEGIN
  DBMS_CLOUD_ADMIN.CREATE_DATABASE_LINK(
    db_link_name       => 'MONGO_LINK',
    hostname           => 'databases<deploy>.db.vcn<deploy>.oraclevcn.com',
    port               => 27017,
    service_name       => 'banking',
    ssl_server_cert_dn => NULL,
    credential_name    => 'MONGO_CRED',
    gateway_params     => JSON_OBJECT('db_type' VALUE 'mongodb'),
    public_link        => FALSE,
    private_target     => TRUE);
END;
/
```

Seed a collection with `mongosh` as `admin`. A direct `mongosh` connection from
the same bastion returns both documents.

```javascript
db.getSiblingDB("banking").support_tickets.insertMany([
  { ticket_id: 1, customer: "Alice Morgan", subject: "Card declined", status: "open" },
  { ticket_id: 2, customer: "Bob Chen", subject: "Wire pending", status: "in_progress" },
]);
```

Query it through the link.

```sql
SELECT * FROM "support_tickets"@MONGO_LINK WHERE ROWNUM <= 1;
```

Expect: one row. Actual: the `ORA-28500 ... object not found` above, from SQLcl
and from a `CREATE OR REPLACE VIEW` in Liquibase alike.

## Variations, all failing the same way

| #   | Collection                 | `service_name` | MongoDB | User setup                                                            | Result             |
| --- | -------------------------- | -------------- | ------- | --------------------------------------------------------------------- | ------------------ |
| 1   | `admin.support_tickets`    | `admin`        | 8.x     | root `admin` in `admin`                                               | `object not found` |
| 2   | `banking.support_tickets`  | `banking`      | 8.x     | root `admin` in `admin` only                                          | `object not found` |
| 3   | `banking.support_tickets`  | `banking`      | 8.x     | `admin` also created in `banking` with `readWrite`                    | `object not found` |
| 4   | `banking.support_tickets`  | `banking`      | 7.x     | root `admin` in `admin`                                               | `object not found` |
| 5   | `admin.probe`              | `banking`      | 7.x     | custom role granting `find/insert/update/remove` on `config.system.sessions` | `object not found` |
| 6   | as 5, with Mongo `logLevel: 3` | `banking`  | 7.x     | as 5                                                                  | `ORA-28511` lost RPC connection |

Also ruled out: network (the bastion reaches the collection directly, and the
gateway authenticates per the server log), collection name casing and
qualification (`"banking"."support_tickets"`), empty versus seeded
collections, and `gateway_params` sub-keys (`HETEROGENEOUS_CONNECTIVITY_INFO`
lists none for `mongodb`).

## What the MongoDB server sees

**Authentication succeeds** after a fallback. With `service_name => 'banking'`
the driver first authenticates against `db=banking` (`UserNotFound`), then
against `db=admin`, which succeeds with SCRAM-SHA-256.

**The first post-auth command is refused.** The driver aggregates
`config.system.sessions`, which the `root` role does not implicitly allow:

```json
{"c":"ACCESS","id":20436,"msg":"Checking authorization failed",
 "attr":{"error":{"code":13,"codeName":"Unauthorized",
   "errmsg":"not authorized on config to execute command { aggregate: \"system.sessions\", pipeline: [ { $limit: 1000 } ], $db: \"config\" }"}}}
```

Granting that privilege (variation 5) removes the log entry but not the
`object not found`.

**No catalog query ever arrives.** With profiling level 2 on `admin` and
`banking` and `logLevel: 3` globally, the only commands from the gateway's IP
are the SASL handshake and the aggregation above. No `listCollections`, no
`find`, no `aggregate` on the target database.

**The gateway crashed once** (variation 6), disclosing its topology:

```
ORA-28511: lost RPC connection to heterogeneous remote agent using
  SID=(DESCRIPTION=(ADDRESS=(PROTOCOL=tcps)
       (HOST=pvtnlb.adbs-private.oraclevcn.com)(PORT=1523))
     (CONNECT_DATA=(SERVICE_NAME=MONGODB)
       (HS_SERVICE_ALIAS=4FD7364ECCF28124E0638C13000A6FE5_svc)
       (HS_SERVICE_ALIAS_DIRECTORY=4FC291E7EA3A050AE063B010000A8172/hs_data))
     (SECURITY=(MY_WALLET_DIRECTORY=/u02/nfsad1/gateway_nfs/gateway_wallets/client/wallet)
               (SSL_SERVER_DN_MATCH=TRUE)(SSL_SERVER_CERT_DN=CN=gateway)))
```

It recovered on the next query and returned `object not found` again.

## Questions for the ADB team

1. What `service_name` maps to in the ODBC connection string the gateway
   builds: the MongoDB database, the auth database, or something else.
2. The MongoDB role the credential user needs. `root` is insufficient for
   `config.system.sessions` and nothing documents more.
3. Whether schema discovery happens at link creation or at query time, and
   whether a cache has to be invalidated.
4. The supported MongoDB major versions for this gateway release.
5. A way to read the gateway's own trace instead of the single-line `ORA-28500` relay.

## Files

- [`database/mongo/init.js`](../database/mongo/init.js) seeds `banking.support_tickets`.
- [`database/liquibase/adb/002-db-links.yaml`](../database/liquibase/adb/002-db-links.yaml) creates `MONGO_CRED` and `MONGO_LINK`.
- [`BACKLOG.md`](../BACKLOG.md), item 3, lists the three edits that switch the view on if the gateway starts working.
