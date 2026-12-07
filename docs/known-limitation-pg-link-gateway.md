# `RUN_TEAM` reliability on the AI Data Gateway

`DBMS_CLOUD_AI_AGENT.RUN_TEAM` fails in three distinct ways on ADB 23.26.x.
Two of them (modes A and B) fire after the agent team has completed its work.
The third (mode C) is the one behind "it fails sometimes and works on the
retry": the agents never got data at all, and whether the call returns an
error or a hollow answer depends on how soon the LLM gave up. This file records
what each failure is, how to tell them apart, and the explanations that were
tried and abandoned.

## Architecture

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

The gateway is OCI-managed: no SSH, no init parameters, no process table. Its
`HS_IDLE_TIMEOUT` is fixed at 5 minutes and is not customer-tunable.

## Mode A — heterogeneous gateway idle drop

A query through `PG_LINK` succeeds, sits idle ~5 minutes, and the next fails:

```
ORA-28511: lost RPC connection to heterogeneous remote agent
ORA-28509: unable to establish a connection to non-Oracle system
ORA-02063: preceding line from PG_LINK
```

The call straight after succeeds — the gateway spawns a fresh worker.

**Mitigation, in place:** `AgentsService.runTeamWithGatewayRetry()` retries once
on `ORA-28511 / ORA-28509 / ORA-02063`.

## Mode B — failure on the return path

The user-visible failure:

```
ORA-20000: ORA-01010: invalid OCI operation
ORA-06512: at "C##CLOUD$SERVICE.DBMS_CLOUD$PDBCS_<build>", line 2305
ORA-06512: at "C##CLOUD$SERVICE.DBMS_CLOUD_AI_AGENT", line 14677
```

**Every task has already SUCCEEDED when this fires.** The catalog shows all
agents green and the synthesised answer present:

```sql
SELECT task_order, agent_name, state,
       ROUND((CAST(end_date AS DATE) - CAST(start_date AS DATE)) * 86400) AS secs
FROM   user_ai_agent_task_history
WHERE  team_exec_id = '<exec>'
ORDER  BY task_order;
```

Only the value's trip back to the caller fails, inside the DBMS_CLOUD HTTP
helper, after a full-length run (50–90 s). The same `DBMS_CLOUD$PDBCS` package
on this build also emits an unsubstituted `my$cloud_domain` in the Generative AI
endpoint. Both look like Oracle-side defects in one package; nothing on the
client side prevents them.

**Mitigation, in place:** `AgentsService.recoverAnswer()` reads the last
SUCCEEDED task's `RESULT` for the conversation and returns it, logging
`event=run_team_recovered`. The caller gets the answer instead of a stack trace.
A rising rate of that event is the evidence to attach to an Oracle SR.

## Mode C — every SQL tool call fails on a fully remote statement

The user-visible failure, after ~135 s:

```
ORA-20053: Job BANKING_INVESTIGATION_TEAM_TASK_0 failed: ORA-20051: Task Order 0
failed with error: Task failed: Maximum total iterations reached without completion.
```

`USER_AI_AGENT_TASK_HISTORY` shows task 0 `FAILED` and tasks 1–3 never
started. The other face of the same fault is a run that reads `SUCCEEDED` after
80 s and returns a generic case file that cites no account, amount or rule: the
agent gave up on its tool before the cap and answered from the prompt alone.

**Mechanism.** A SQL tool is `DBMS_CLOUD_AI.GENERATE(action => 'runsql')` over
the profile's `object_list`. When every table in the generated statement sits
behind the same database link, Oracle ships the statement to that site whole: a
*fully remote statement*, shown as `SELECT STATEMENT REMOTE` in the plan. The
execution path inside `DBMS_CLOUD_AI` cannot run one and reports

```
ORA-16950: Remote mapped cursors are not supported by this feature.
```

The same statement runs from a plain session, and through every public
`DBMS_SQL` route (`PARSE`/`DESCRIBE_COLUMNS`/`EXECUTE`/`FETCH_ROWS`,
`TO_REFCURSOR`, `TO_CURSOR_NUMBER`, `RETURN_RESULT`), so the rejection is
internal to the package. Both links are affected: `ORAFREE_LINK` and `PG_LINK`.

The tool does not raise. The failure comes back as a successful tool result
whose text starts `Sorry, unfortunately a valid SELECT statement could not be
generated` and ends `Exception encountered: ORA-16950`, so the agent rephrases
and calls the tool again. The cap is 20 tool calls per task (measured; the
attribute is not documented), after which the task fails with the `ORA-20053`
above. The outcome of a run therefore depends on when the LLM stops retrying,
which is why the failure looked random. A statement the remote site cannot own
on its own, such as one ending in `FETCH FIRST 3 ROWS ONLY`, is not shipped
whole and succeeds, so an occasional tool call did return data.

**Fix, in place:** every `V_BNK_*` view in
[`004-banking-views-extended.yaml`](../database/liquibase/adb/004-banking-views-extended.yaml)
ends in `WHERE ROWNUM >= 1`. The predicate is always true, but `ROWNUM` makes
the view non-mergeable, so a statement over these views is never fully remote:
each remote table is fetched on its own and joined and filtered on the
gateway. The PostgreSQL gateway also stops seeing `UPPER()` and subqueries
inside joins, which it rejects with `ORA-02070`; Select AI generates
`UPPER(col) = UPPER('...')` for every string comparison, so that error was the
compliance agent's second way to lose a tool call.

Fetching PostgreSQL rows onto the ADB side exposes a third gateway rule: a
PostgreSQL `text` column arrives as Oracle `LONG`, which cannot be filtered,
joined through, passed to a function or rendered as JSON (`ORA-00997`,
`ORA-00932`). The `description` columns of `policies` and `rules` are therefore
`varchar(1000)` in
[`004-description-varchar.yaml`](../database/liquibase/postgres/004-description-varchar.yaml),
which the gateway maps to `VARCHAR2(1000)`. A view compiled while the column
was still `text` keeps the `LONG` type until `ALTER VIEW ... COMPILE`.

The shapes tried, with plain SQL against one view, a three-way join on the
Oracle link, and a two-view join on the PostgreSQL link:

| View ends in                                     | Oracle single | Oracle join | PG single | PG join                               | PG join with `UPPER()`        |
| ------------------------------------------------ | ------------- | ----------- | --------- | ------------------------------------- | ----------------------------- |
| nothing                                          | fully remote  | fully remote | fully remote | fully remote                      | `ORA-02070` (UPPER)           |
| `CROSS JOIN DUAL`                                | ok            | ok          | ok        | `ORA-02025` (all tables must be remote) | `ORA-02025`                 |
| `WHERE 1 = (SELECT 1 FROM DUAL)`                 | ok            | ok          | ok        | `ORA-02070` (subqueries)              | `ORA-02070` (UPPER)           |
| `WHERE SYS_CONTEXT('USERENV','DB_NAME') IS NOT NULL` | ok        | ok          | ok        | `ORA-02070` (IS NOT NULL)             | `ORA-02070` (UPPER)           |
| `WHERE ROWNUM >= 1`                              | ok            | ok          | ok        | ok                                    | ok                            |

"Fully remote" means Select AI fails the call with `ORA-16950`. The first
three alternatives also pass Select AI on the Oracle link; only the last passes
the compliance agent's rules-to-policies join on PostgreSQL.

**Detection:** tool failures are invisible in `USER_AI_AGENT_TASK_HISTORY`.
List them from the tool history:

```sql
SELECT x.team_exec_id, x.task_order, x.tool_name,
       REGEXP_SUBSTR(x.output, 'ORA-[0-9]+[^"]*') AS ora
FROM   user_ai_agent_tool_history x
WHERE  x.start_date > SYSTIMESTAMP - 1
AND    DBMS_LOB.INSTR(x.output, 'Exception encountered') > 0
ORDER  BY x.start_date DESC;
```

Expect: no rows. A view created without the predicate shows up here as a
stream of `ORA-16950` rows against one tool.

## Telling the modes apart

| Elapsed                 | Meaning                                                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------- |
| < 100 ms, fail          | Parameter validation — e.g. ORA-20050, see [`run-team-conversation-contract.md`](run-team-conversation-contract.md) |
| 300–450 ms, fail        | Gateway error surfacing through the agent path (mode A)                                                             |
| 50–90 s, fail           | Mode B — check `user_ai_agent_task_history`; the answer is probably there                                           |
| ~135 s, fail, ORA-20053 | Mode C — task 0 hit the 20-call cap; run the tool-history query                                                     |
| 50–150 s, ok, no data in the answer | Mode C, agent gave up early — run the tool-history query                                                |
| 50–150 s, ok            | Normal. Latency varies widely with LLM load; a slow call is not a fault                                             |

On ADB 23.26.x, `RUN_TEAM` creates **no user-visible `DBMS_SCHEDULER` jobs**.
`USER_SCHEDULER_JOB_RUN_DETAILS` holds no `<TEAM_NAME>_TASK_%` rows, so any
diagnosis depending on `additional_info` from that view returns nothing.
Per-task truth lives in `USER_AI_AGENT_TASK_HISTORY`, joined to
`USER_AI_AGENT_TEAM_HISTORY` on `TEAM_EXEC_ID`; per-tool-call truth lives in
`USER_AI_AGENT_TOOL_HISTORY`.

## Abandoned explanations

Recorded so they are not re-tried. Each was measured, not assumed. The success
counts below judged a run by `RUN_TEAM` returning, not by its tool calls; a run
that returns can carry zero successful tool calls (mode C).

| Theory                                                                                                 | Why it was dropped                                                                                                                                                                                                                |
| ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **A scheduler-worker "wedge" caches a dead `PG_LINK` OCI handle**, fast-failing `TASK_0` in 300–450 ms | This build runs no per-task scheduler jobs, so the mechanism cannot apply. Observed failures take 50–90 s with every task SUCCEEDED.                                                                                              |
| **A 60 s keep-warm `RUN_TEAM` prevents that wedge**                                                    | It never completed once. Sharing one conversation across ticks made each run slower until it passed the 300 s query timeout; every tick was then cancelled, leaving `RUNNING` rows and leaked UTL_HTTP handles. Removed entirely. |
| **Re-using a conversation across turns hangs `RUN_TEAM`**                                              | Measured: first run 8.2 s, second run on the same conversation 18.2 s. It degrades with history length but does not hang. Each turn still gets a fresh conversation, because the degradation is real.                             |
| **Two `RUN_TEAM` calls starting together collide**                                                     | Three simultaneous pairs, 6/6 succeeded.                                                                                                                                                                                          |
| **The keep-warm caused the failures and the latency spikes**                                           | With it disabled, 10/10 succeeded but latency was unchanged — mean 74 s vs 80 s, max 144 s vs 152 s. The spikes are LLM variance.                                                                                                 |
| **The iteration cap is LLM flakiness**                                                                 | Every one of the 20 tool calls in the failed task carried `ORA-16950`; the LLM was retrying a tool that could not succeed (mode C).                                                                                               |

The durable lessons: **latency variance is not a fault signal**, a failing
`RUN_TEAM` is not evidence that the agents failed, and a `SUCCEEDED` run is not
evidence that the tools worked. Read `user_ai_agent_tool_history` before
theorising.

## Related

- [`federated-queries.md`](federated-queries.md) — gateway link setup for all engines.
- [`known-limitation-mongodb-federation.md`](known-limitation-mongodb-federation.md) — MongoDB is not federated.
- [`troubleshooting.md`](troubleshooting.md) — day-two diagnostics and the log guide.
