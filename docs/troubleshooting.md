# Troubleshooting

Day-two cheat sheet for the four tiers: ops, databases, backend, frontend.
Work top-down: probe from ops, hop to the host, read the logs, inspect the
rendered configs.

## Get onto ops

```bash
./manage.py status        # prints the ops public IP and the SSH command
ssh opc@<ops_public_ip>
```

Everything below assumes a shell on ops. The `opc` login sources
`~/endpoints.env`, which exports the private IPs of the other tiers as
`$BACKEND`, `$FRONTEND`, `$DATABASES`.

## Probe everything from ops

```bash
echo "back=$BACKEND front=$FRONTEND db=$DATABASES"

# backend
curl -i http://$BACKEND:8080/actuator/health
curl -i http://$BACKEND:8080/api/v1/health
curl -i "http://$BACKEND:8080/api/v1/query?table=accounts&route=direct&runId=manual"
curl -i "http://$BACKEND:8080/api/v1/query?table=accounts&route=federated&runId=manual"

# frontend
curl -sI http://$FRONTEND

# databases (port only, no auth)
nc -zv $DATABASES 1521          # Oracle Free
nc -zv $DATABASES 5432          # Postgres
nc -zv $DATABASES 27017         # Mongo

# load balancer, from your laptop
curl -i http://$(terraform -chdir=deploy/terraform output -raw lb_public_ip)/api/v1/health
```

`nc` fails with "no route to host": firewall or routing. `nc` succeeds but the
SQL or curl call fails: the service is up, read its logs.

## Connect to the four databases

The ops role installs SQLcl, `psql` and `mongosh` and saves a connection for
each engine. The shortcuts live in `/home/opc/bin/`.

| Database                   | Command   | Behind the scenes                                   |
| -------------------------- | --------- | --------------------------------------------------- |
| AI Data Gateway (ADB 26ai) | `adb`     | `sql -name adb`, SQLcl saved connection via wallet  |
| Oracle Free 26ai           | `orafree` | `sql -name orafree`, SQLcl saved connection         |
| PostgreSQL 18              | `pg`      | `psql -h $DATABASES -U postgres -d postgres`        |
| MongoDB 8                  | `mg`      | `mongosh mongodb://admin:…@$DATABASES:27017/admin`  |

```sql
-- adb
SELECT * FROM USER_DB_LINKS;
SELECT * FROM V_ACCOUNTS;

-- orafree
SELECT table_name FROM user_tables;
```

```bash
pg -c 'SELECT * FROM policies;'
mg --eval 'db.support_tickets.find().toArray()'
```

### Raw credentials

Cloud-init wrote the passwords to `/home/opc/ansible_params.json` (mode 0600).

```bash
jq -r .adb_admin_password   /home/opc/ansible_params.json   # ADMIN on the gateway
jq -r .oracle_db_password   /home/opc/ansible_params.json   # SYSTEM on Oracle Free
jq -r .postgres_db_password /home/opc/ansible_params.json
jq -r .mongo_db_password    /home/opc/ansible_params.json
```

Mongo passwords often contain `#`, `@` or `/`, which a URI needs
percent-encoded, otherwise `mongosh` fails with `Password contains unescaped
characters`:

```bash
MONGO_PWD=$(jq -r '.mongo_db_password | @uri' /home/opc/ansible_params.json)
echo "mongodb://admin:${MONGO_PWD}@${DATABASES}:27017/admin"
```

## Hop to a private host

Only ops has a public IP. The same key is authorized on every host.

```bash
# from your laptop
ssh -A opc@<ops_public_ip>

# then on ops
ssh -o StrictHostKeyChecking=accept-new opc@$DATABASES
ssh -o StrictHostKeyChecking=accept-new opc@$BACKEND
ssh -o StrictHostKeyChecking=accept-new opc@$FRONTEND

# or single-hop from your laptop
ssh -J opc@<ops_public_ip> opc@<private_ip>
```

## Read logs

| What                         | Where                                                 |
| ---------------------------- | ----------------------------------------------------- |
| bootstrap (per host)         | `sudo tail -200 /var/log/aidatagateway-bootstrap.log` |
| ansible run (per host)       | `tail -200 /home/opc/ansible-playbook.log`            |
| liquibase + mongosh seed     | `sudo cat /home/opc/liquibase.log` (ops only)         |
| systemd unit                 | `sudo journalctl -u <unit> -n 200 --no-pager`         |
| podman container (databases) | `sudo podman logs --tail 200 <oracle/postgres/mongo>` |

Unit names: `oracle`, `postgres`, `mongo` on databases; `app` on backend;
`nginx` on frontend; `aidatagateway-bootstrap` on every tier, which exits 0
once `/var/lib/aidatagateway/bootstrap.ok` exists. Ops runs no long-lived
service.

```bash
sudo systemctl status oracle postgres mongo --no-pager   # databases
sudo systemctl status app --no-pager                     # backend
sudo systemctl status nginx --no-pager                   # frontend
```

## Mine the backend log

Every line is `key=value` after a `rid=` request id. The log is
`/opt/app/logs/app.log`, also reachable without SSH:

```bash
curl -s -H 'Range: bytes=-200000' http://<lb_public_ip>/actuator/logfile
```

Every HTTP response carries `X-Request-Id`, which tags every line the request
produced:

```bash
curl -si http://<lb>/api/v1/agents -d '{"prompt":"..."}' -H 'Content-Type: application/json' | grep -i x-request-id
grep 'rid=<id>' app.log
```

| Event                | Emitted when                                               | Useful fields                                  |
| -------------------- | ---------------------------------------------------------- | ---------------------------------------------- |
| `http`               | every request completes (DEBUG)                            | `method` `path` `status` `elapsed_ms`          |
| `db_query`           | a table is read                                            | `table` `route` `engine` `rows` `elapsed_ms`   |
| `db_query_failed`    | that read throws                                           | plus `cause`                                   |
| `run_team_start`     | an agent run begins                                        | `conv` `team` `prompt_chars` `threaded`        |
| `run_team_done`      | it returns normally                                        | `elapsed_ms` `answer_chars`                    |
| `run_team_recovered` | `RUN_TEAM` threw but the answer was recovered              | `elapsed_ms` `answer_chars` `ora`              |
| `run_team_failed`    | it threw with nothing recoverable                          | `elapsed_ms` `ora`                             |
| `run_team_retry`     | the gateway idle-drop retry fired                          | `attempt` `cause`                              |
| `agent_task`         | one line per agent in the run                              | `agent` `task` `state` `duration_ms`           |
| `agent_tool`         | one line per Select AI tool call                           | `tool` `agent` `duration_ms` `output_chars`    |
| `readiness`          | a component changes state                                  | `component` `state` `from` `cause`             |

```bash
# agent runs: recovered vs failed
grep -c run_team_recovered app.log ; grep -c run_team_failed app.log

# latency profile of agent runs (spikes are LLM variance, not faults)
grep -o 'event=run_team_done.*elapsed_ms=[0-9]*' app.log | grep -o 'elapsed_ms=[0-9]*' | sort -t= -k2 -n | tail

# which agent or tool is slow
grep 'event=agent_task' app.log | grep -o 'agent=[A-Z_]* .*duration_ms=[0-9]*'
grep 'event=agent_tool' app.log | grep -o 'tool=[A-Z_]* .*duration_ms=[0-9]*'

# direct vs federated cost per table
grep 'event=db_query ' app.log | grep -o 'table=[a-z_]* route=[a-z]* engine=[a-z]* .*elapsed_ms=[0-9.]*'

# did a tier flap?
grep 'event=readiness' app.log
```

Levels are live-adjustable through actuator:

```bash
curl -X POST http://<lb>/actuator/loggers/dev.victormartin.aidatagateway \
  -H 'Content-Type: application/json' -d '{"configuredLevel":"DEBUG"}'
```

## Agent path

```bash
F=<lb_public_ip from ./manage.py status>

# end to end (expect ok=true; 50-90 s is normal, 150 s still normal under load)
curl -sS --max-time 200 http://$F/api/v1/diag/agents/sanity | jq .

# runs that failed on the return path but still delivered an answer
curl -sS -H 'Range: bytes=-200000' http://$F/actuator/logfile | grep -c run_team_recovered

# per-agent and per-tool timings
curl -sS -H 'Range: bytes=-200000' http://$F/actuator/logfile | grep -E "event=agent_(task|tool)" | tail -20
```

To read a failure, use the elapsed-time table in
[`run-team-failures.md`](run-team-failures.md). Its detection query lists the
tool calls that failed; run it on `adb` and expect no rows.

## Federated path

If `route=direct` works but `route=federated` does not, check the links on
`adb`. The backend reads the `V_*` views; Select AI reads the `V_BNK_*` views.
Both families are listed in [`federated-queries.md`](federated-queries.md).

```sql
SELECT db_link, host, created FROM user_db_links;

-- one hop per link (MONGO_LINK is expected to fail, see known-limitation-mongodb-federation.md)
SELECT COUNT(*) FROM accounts@ORAFREE_LINK;
SELECT COUNT(*) FROM "public"."policies"@PG_LINK;

-- the views
SELECT * FROM V_ACCOUNTS;
SELECT * FROM V_BNK_POLICIES;
```

## Inspect rendered configs

```bash
cat  /home/opc/endpoints.env
jq . /home/opc/ansible_params.json        # rendered passwords and project vars
ls   /home/opc/wallet/                    # ADB wallet (ops, backend)
sudo cat /opt/app/config/application.yaml  # backend config (backend)
sudo systemctl cat oracle                 # rendered unit (databases)
sudo systemctl cat app                    # rendered unit (backend)
```

## Re-run ansible on a tier

All roles are idempotent. The inventory is named after the tier; the artifact
path is the same everywhere. For ops, `./manage.py deploy` does this from your
laptop.

```bash
sudo ANSIBLE_PYTHON_INTERPRETER=/usr/bin/python3 ansible-playbook \
    -i /home/opc/$(hostname -s | sed 's/[0-9a-z]\{2\}$//').ini \
    --extra-vars @/home/opc/ansible_params.json \
    /home/opc/artifact/server.yaml
```

## Re-run the bootstrap

The bootstrap unit already retries every 60 s until the `.ok` file exists. Read
why it keeps failing, then let it retry or force an attempt.

```bash
sudo journalctl -u aidatagateway-bootstrap -n 50 --no-pager
sudo tail -100 /var/log/aidatagateway-bootstrap.log
sudo systemctl restart aidatagateway-bootstrap
```

## Liquibase lock after a dropped session

ADB sometimes drops the JDBC session mid-run (`ORA-17008: Closed connection`).
The changeset's DDL has auto-committed but its `DATABASECHANGELOG` row was
never written, and the `DATABASECHANGELOGLOCK` row stays held, so the next run
fails with `Could not acquire change log lock`. Every changeset is idempotent,
so releasing the lock and re-running converges.

```bash
cd /home/opc/database/liquibase/adb
sudo /usr/local/bin/liquibase --defaults-file=liquibase.properties releaseLocks
sudo /usr/local/bin/liquibase --defaults-file=liquibase.properties update
```

## Reseed the banking data

```bash
cd /home/opc/database/liquibase/oracle
liquibase --defaults-file=liquibase.properties rollback-count 2
liquibase --defaults-file=liquibase.properties update

cd /home/opc/database/liquibase/postgres
liquibase --defaults-file=liquibase.properties rollback-count 2
liquibase --defaults-file=liquibase.properties update

# Mongo
mg admin --eval 'db.support_tickets.drop()'
mg /home/opc/database/mongo/init.js
```
