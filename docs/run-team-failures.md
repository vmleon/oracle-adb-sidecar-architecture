# `RUN_TEAM` failure modes

`DBMS_CLOUD_AI_AGENT.RUN_TEAM` fails in four distinct ways on ADB 23.26.x.
Read the elapsed time first: it tells the modes apart faster than the ORA
number, and `ORA-01010` appears in more than one of them.

| Elapsed    | Outcome                                                      | Mode                               |
| ---------- | ------------------------------------------------------------ | ---------------------------------- |
| < 100 ms   | `ORA-20050: Conversation id=... does not exist`              | [1. Unregistered conversation id](#1-unregistered-conversation-id) |
| 300–450 ms | `ORA-28511` / `ORA-28509` / `ORA-02063 ... from PG_LINK`     | [2. Gateway idle drop](#2-gateway-idle-drop) |
| 50–90 s    | `ORA-20000: ORA-01010: invalid OCI operation`                | [3. Return-path failure](#3-return-path-failure) |
| ~135 s     | `ORA-20053 ... Maximum total iterations reached`             | [4. Fully remote statement](#4-fully-remote-statement) |
| 50–150 s   | Success, but the answer cites no account, amount or rule     | 4 again: the agent gave up before the cap |
| 50–150 s   | Success with data                                            | Normal. Latency varies with LLM load; 150 s was measured on a healthy system. |
| any, within 2 h of `provision` | OCI Generative AI refuses to authorise          | Resource-principal token cache. [`DEPLOY.md`](../DEPLOY.md), Tenancy permissions. |

How the pieces connect:

```
ADMIN session ──► DBMS_CLOUD_AI_AGENT.RUN_TEAM
                        │
                        ├── OCI Generative AI over UTL_HTTP (per agent)
                        │
                        └── SQL tools ──► DBMS_CLOUD_AI.GENERATE(action => 'runsql')
                                            └── V_BNK_* views
                                                  ├── ORAFREE_LINK  (Oracle-to-Oracle)
                                                  └── PG_LINK       (heterogeneous gateway)
```

Modes 2, 3 and 4 are all handled in
[`AgentsService`](../src/backend/src/main/java/dev/victormartin/aidatagateway/back/agents/AgentsService.java)
and all leave a line in the backend log. The log events are listed in
[`troubleshooting.md`](troubleshooting.md).

## 1. Unregistered conversation id

```
ORA-20050: Conversation id=<uuid> does not exist.
ORA-06512: at "C##CLOUD$SERVICE.DBMS_CLOUD$PDBCS_260617_0", line 2291
ORA-06512: at "C##CLOUD$SERVICE.DBMS_CLOUD_AI_AGENT", line 14004
```

**Cause.** `RUN_TEAM` validates the `conversation_id` in `params` against
`USER_CLOUD_AI_CONVERSATIONS` and rejects ids it has never seen. Ids must come
from `DBMS_CLOUD_AI.CREATE_CONVERSATION`, called by the same database user.
The Oracle docs say only that a new id "starts a new conversation thread"; the
rejection is the behaviour observed on 23.26.x.
Omitting `params` fails too, with `ORA-01400: cannot insert NULL into
...CONVERSATION_PROMPT$.CONVERSATION_ID#`.

```sql
SELECT DBMS_CLOUD_AI.CREATE_CONVERSATION('{"title":"probe"}') FROM DUAL;

SELECT DBMS_CLOUD_AI_AGENT.RUN_TEAM(
         'BANKING_INVESTIGATION_TEAM',
         'reply with OK.',
         '{"conversation_id":"<id from the call above>"}')
FROM DUAL;
```

**Fix, in place.** The backend creates a conversation per call. A
client-supplied id that raises `ORA-20050` is retried once on a fresh
conversation, so the answer loses prior context instead of failing. Reusing one
conversation across turns is supported but slows down as history grows (8.2 s
for a first run, 18.2 s for a second), which is why turns are not threaded.

`USER_AI_AGENT_TEAM_HISTORY.CONVERSATION_ID` holds the caller's id and is the
join key to `TEAM_EXEC_ID`. The task-level `CONVERSATION_PARAMS` holds internal
per-task ids and never matches it.

Oracle patches `DBMS_CLOUD_AI_AGENT` in place, so validation rules can change
without a deploy on this side. If this mode reappears, compare the package
build date with the last known-good run.

```sql
SELECT object_name, last_ddl_time FROM all_objects
WHERE  owner = 'C##CLOUD$SERVICE'
AND    object_name = 'DBMS_CLOUD_AI_AGENT' AND object_type = 'PACKAGE';
```

## 2. Gateway idle drop

```
ORA-28511: lost RPC connection to heterogeneous remote agent
ORA-28509: unable to establish a connection to non-Oracle system
ORA-02063: preceding line from PG_LINK
```

**Cause.** The OCI-managed PostgreSQL gateway drops its worker after 5 idle
minutes (observed; the docs state no timeout). `RUN_TEAM` touches every entry in
`USER_DB_LINKS`, so a call that lands on a dead worker fails fast, and the next
call gets a fresh worker and succeeds.

**Fix, in place.** One transparent retry on these three errors, logged as
`event=run_team_retry`. Two consecutive failures mean the gateway is really
down: check `/api/v1/diag/links/probe`.

## 3. Return-path failure

```
ORA-20000: ORA-01010: invalid OCI operation
ORA-06512: at "C##CLOUD$SERVICE.DBMS_CLOUD$PDBCS_<build>", line 2305
ORA-06512: at "C##CLOUD$SERVICE.DBMS_CLOUD_AI_AGENT", line 14677
```

**Cause.** Every task has already `SUCCEEDED` and the synthesised answer is in
the catalog. Only the value's trip back to the caller fails, inside the
`DBMS_CLOUD$PDBCS` HTTP helper, after a full-length run. The same package emits
an unsubstituted `my$cloud_domain` in the Generative AI endpoint on this build,
so both look like one Oracle-side defect.

```sql
SELECT task_order, agent_name, state,
       ROUND((CAST(end_date AS DATE) - CAST(start_date AS DATE)) * 86400) AS secs
FROM   user_ai_agent_task_history
WHERE  team_exec_id = '<exec>'
ORDER  BY task_order;
```

**Fix, in place.** The backend reads the last `SUCCEEDED` task's `RESULT` for
the conversation and returns it, logging `event=run_team_recovered`. A rising
count of that event is the evidence to attach to an Oracle SR.

## 4. Fully remote statement

```
ORA-20053: Job BANKING_INVESTIGATION_TEAM_TASK_0 failed: ORA-20051: Task Order 0
failed with error: Task failed: Maximum total iterations reached without completion.
```

**Cause.** A SQL tool is `DBMS_CLOUD_AI.GENERATE(action => 'runsql')` over the
profile's `object_list`. When every table in the generated statement sits
behind one database link, Oracle ships the statement to that site whole (a
*fully remote statement*, `SELECT STATEMENT REMOTE` in the plan), and the
execution path inside `DBMS_CLOUD_AI` rejects it:

```
ORA-16950: Remote mapped cursors are not supported by this feature.
```

The same statement runs from a plain session and through every public
`DBMS_SQL` route, so the rejection is internal to the package. Both links are
affected. No Oracle doc describes the restriction.

The tool never raises. The failure comes back as a successful tool result whose
text starts `Sorry, unfortunately a valid SELECT statement could not be
generated` and ends `Exception encountered: ORA-16950`, so the agent rephrases
and calls again. After 20 tool calls (measured, undocumented) the task fails
with the `ORA-20053` above. An agent that gives up earlier answers from the
prompt alone and the run reads `SUCCEEDED`. That is why the failure looked
random.

**Fix, in place.** Every `V_BNK_*` view in
[`004-banking-views-extended.yaml`](../database/liquibase/adb/004-banking-views-extended.yaml)
ends in `WHERE ROWNUM >= 1`. The predicate is always true, but `ROWNUM` makes
the view non-mergeable, so each remote table is fetched on its own and joined
and filtered on the gateway. It also keeps `UPPER()` and subqueries out of the
SQL handed to the PostgreSQL gateway, which rejects them in joins with
`ORA-02070`; Select AI writes `UPPER(col) = UPPER('...')` for every string
comparison.

Fetching PostgreSQL rows onto the gateway side exposes one more rule: a
PostgreSQL `text` column arrives as Oracle `LONG`, which cannot be filtered,
joined, passed to a function or rendered as JSON (`ORA-00997`, `ORA-00932`).
The `description` columns of `policies` and `rules` are `varchar(1000)` in
[`004-description-varchar.yaml`](../database/liquibase/postgres/004-description-varchar.yaml)
for that reason. A view compiled while the column was `text` keeps `LONG`
until `ALTER VIEW ... COMPILE`.

Shapes tried, with plain SQL against one view, a three-way join on the Oracle
link, and a two-view join on the PostgreSQL link:

| View ends in                                         | Oracle single | Oracle join  | PG single    | PG join                                 | PG join with `UPPER()` |
| ---------------------------------------------------- | ------------- | ------------ | ------------ | --------------------------------------- | ---------------------- |
| nothing                                              | fully remote  | fully remote | fully remote | fully remote                            | `ORA-02070` (UPPER)    |
| `CROSS JOIN DUAL`                                    | ok            | ok           | ok           | `ORA-02025` (all tables must be remote) | `ORA-02025`            |
| `WHERE 1 = (SELECT 1 FROM DUAL)`                     | ok            | ok           | ok           | `ORA-02070` (subqueries)                | `ORA-02070` (UPPER)    |
| `WHERE SYS_CONTEXT('USERENV','DB_NAME') IS NOT NULL` | ok            | ok           | ok           | `ORA-02070` (IS NOT NULL)               | `ORA-02070` (UPPER)    |
| `WHERE ROWNUM >= 1`                                  | ok            | ok           | ok           | ok                                      | ok                     |

## Detection

Tool failures are invisible in `USER_AI_AGENT_TASK_HISTORY`. List them from the
tool history:

```sql
SELECT x.team_exec_id, x.task_order, x.tool_name,
       REGEXP_SUBSTR(x.output, 'ORA-[0-9]+[^"]*') AS ora
FROM   user_ai_agent_tool_history x
WHERE  x.start_date > SYSTIMESTAMP - 1
AND    DBMS_LOB.INSTR(x.output, 'Exception encountered') > 0
ORDER  BY x.start_date DESC;
```

Expect: no rows. A view without the `ROWNUM` predicate shows as a stream of
`ORA-16950` rows against one tool.

Where the truth lives on this build: `RUN_TEAM` creates no user-visible
`DBMS_SCHEDULER` jobs, so `USER_SCHEDULER_JOB_RUN_DETAILS` is empty. Per-task
state is in `USER_AI_AGENT_TASK_HISTORY`, joined to
`USER_AI_AGENT_TEAM_HISTORY` on `TEAM_EXEC_ID`. Per-tool-call state is in
`USER_AI_AGENT_TOOL_HISTORY`.

## Abandoned explanations

Each was measured, not assumed. Recorded so they are not re-tried.

| Theory                                                            | Why it was dropped                                                                                                                                      |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A scheduler worker caches a dead `PG_LINK` handle and fast-fails  | This build runs no per-task scheduler jobs. Observed failures take 50–90 s with every task `SUCCEEDED`.                                                 |
| A 60 s keep-warm `RUN_TEAM` keeps the gateway alive               | Never completed once. Sharing one conversation across ticks slowed each run until it passed the 300 s timeout, leaving `RUNNING` rows and leaked handles. |
| Re-using a conversation across turns hangs `RUN_TEAM`             | It degrades with history length (8.2 s, then 18.2 s) but does not hang.                                                                                 |
| Two `RUN_TEAM` calls starting together collide                    | Three simultaneous pairs, 6/6 succeeded.                                                                                                                |
| The keep-warm caused the latency spikes                           | With it disabled, 10/10 succeeded and latency was unchanged (mean 74 s vs 80 s, max 144 s vs 152 s). The spikes are LLM variance.                        |
| The iteration cap is LLM flakiness                                | Every one of the 20 tool calls in the failed task carried `ORA-16950`.                                                                                  |

Three lessons: latency variance is not a fault signal, a failing `RUN_TEAM`
does not mean the agents failed, and a `SUCCEEDED` run does not mean the tools
worked. Read `user_ai_agent_tool_history` before theorising.

## Related

- [`federated-queries.md`](federated-queries.md), the links and views the tools read.
- [`known-limitation-mongodb-federation.md`](known-limitation-mongodb-federation.md), why MongoDB is not behind a link.
- [`troubleshooting.md`](troubleshooting.md), probes and the log guide.
