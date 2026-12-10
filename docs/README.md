# Docs

Deep dives. Start at [`../README.md`](../README.md) for what the demo is and
[`../DEPLOY.md`](../DEPLOY.md) to stand it up.

## By symptom

| You see                                                              | Open                                                                                         |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `RUN_TEAM` fails, or succeeds with an answer that cites no data      | [run-team-failures.md](run-team-failures.md)                                                 |
| `ORA-16950` in the tool history                                      | [run-team-failures.md](run-team-failures.md), mode 4                                         |
| `ORA-28511` lost RPC connection                                      | [run-team-failures.md](run-team-failures.md), mode 2                                         |
| `ORA-20050` conversation does not exist                              | [run-team-failures.md](run-team-failures.md), mode 1                                         |
| `object not found` through `MONGO_LINK`                              | [known-limitation-mongodb-federation.md](known-limitation-mongodb-federation.md)             |
| `ORA-20000: Invalid host name` creating a link                       | [federated-queries.md](federated-queries.md)                                                 |
| `relation "postgres.x" does not exist`, then `transaction is aborted` | [federated-queries.md](federated-queries.md), PostgreSQL rules                               |
| Liquibase `Could not acquire change log lock`                        | [troubleshooting.md](troubleshooting.md)                                                     |
| A tier never comes `UP`                                              | [troubleshooting.md](troubleshooting.md)                                                     |

## By topic

| File                                                                             | What it covers                                                                                  |
| -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| [ai-data-gateway.md](ai-data-gateway.md)                                         | The AI Data Gateway pattern explained for DBAs: naming, the four federation mechanisms, Q&A.    |
| [federated-queries.md](federated-queries.md)                                     | One database link per engine, the views over them, and the rules of the PostgreSQL gateway.     |
| [run-team-failures.md](run-team-failures.md)                                     | The four ways `RUN_TEAM` fails, how to tell them apart by elapsed time, and the fix for each.    |
| [known-limitation-mongodb-federation.md](known-limitation-mongodb-federation.md) | Reproducer for the MongoDB gateway returning `object not found` for every collection.           |
| [troubleshooting.md](troubleshooting.md)                                         | Day-two cheat sheet: reach each host, probe each database, read each log, re-run a playbook.    |
