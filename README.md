# Live AI Hub using the AI Data Gateway

![Live AI Hub architecture](images/ai-data-gateway.png)

**Keep your application and your databases. Attach Autonomous AI Database 26ai
alongside them as the AI Data Gateway, and layer AI features on top.**

The gateway reaches the production databases over database links and exposes
their tables as views. Select AI runs NL2SQL over those views; a vector RAG
index and a four-agent team built with the Select AI Agent framework sit on
top. The application is unchanged: it keeps its own connections, and only the
AI features call the gateway. Oracle's name for the pattern is the **Live AI
Hub**, formerly the AI Proxy Database; this repo calls it the AI Data Gateway.

NL2SQL and the agent team also run on Oracle Database 19c (19.30 or later).
Only the vector index and RAG need 26ai.

```mermaid
flowchart LR
    classDef existing fill:#F5F2EE,stroke:#6B6560,color:#2C2723
    classDef gateway  fill:#FDF3F1,stroke:#C74634,color:#2C2723
    classDef ai       fill:#FFF4DC,stroke:#A88040,color:#542

    subgraph current ["Current System — unchanged"]
        direction TB
        app[Your application<br/>frontend + backend]:::existing
        oracle[(Oracle DB Free 26ai<br/>stand-in for Oracle 19c<br/>customers · accounts<br/>transactions · branches)]:::existing
        postgres[(PostgreSQL<br/>policies · rules)]:::existing
        mongo[(MongoDB<br/>support_tickets)]:::existing
        app --> oracle
        app --> postgres
        app --> mongo
    end

    subgraph gatewaybox ["AI Data Gateway — added alongside (Autonomous AI Database 26ai)"]
        direction TB
        adb[(Autonomous AI Database 26ai)]:::gateway
        agents[Select AI Agent framework<br/>multi-agent teams]:::ai
        nl2sql[Select AI NL2SQL<br/>V_BNK_* views]:::ai
        rag[Hybrid Vector Index<br/>policy-doc RAG]:::ai
        adb --- agents
        adb --- nl2sql
        adb --- rag
    end

    app -. opt-in: AI calls .-> adb
    adb -. DB_LINK reads .-> oracle
    adb -. DB_LINK reads .-> postgres
```

## The six screens

One banking dataset, six routes over it. [`DEMO.md`](DEMO.md) walks them in
presentation order.

| Route              | What it shows                                                                   |
| ------------------ | ------------------------------------------------------------------------------- |
| `/risk`            | Compliance dashboard off the production databases only, no gateway in the loop |
| `/fraud`           | Cycle, fan-out and structuring detection via SQL Property Graph on the gateway  |
| `/app`             | The backend's direct JDBC/Mongo connections, with latency badges                |
| `/ai-data-gateway` | The same five cards routed through the gateway's `DB_LINK` views                |
| `/agents`          | A four-agent investigation team running inside the database via `RUN_TEAM`     |
| `/measurements`    | Direct versus federated latency, with distribution and p95                      |

## Layout

```
manage.py                 CLI: setup, build, provision, deploy, status, reset, teardown
tests/                    pure-function tests for the CLI helpers
deploy/
  terraform/              OCI stack: VCN, ADB 26ai, 4 computes, LB, Object Storage
    modules/adbs/         Autonomous AI Database 26ai + wallet
    modules/tier/         One compute per tier, with the self-retrying bootstrap
  ansible/                One playbook per tier, run locally by cloud-init
    ops/opstools/         Jump-host tools, SQLcl, Liquibase for all four engines
    frontend/webstack/    nginx + SPA
    backend/appstack/     Java 25 + jar + systemd
    databases/dbstack/    Oracle Free 26ai, PostgreSQL 18, MongoDB 8 containers
src/
  backend/                Java 25 / Gradle / Spring Boot 4.1
  frontend/               Angular 22
database/
  liquibase/{adb,oracle,postgres}/   YAML changelogs + liquibase.properties.j2
  mongo/init.js                       mongosh schema seed
  banking-policy-docs/                Markdown policy docs behind the RAG index
docs/                     deep dives, indexed by docs/README.md
```

## Getting started

Install the CLI and its dependencies.

```bash
python3 -m venv .venv && source .venv/bin/activate && pip install -e ".[dev]"
```

Then follow [`DEPLOY.md`](DEPLOY.md): `setup`, `build`, `provision`, `status`.

## Where to go

| You want to                                  | Open                                                           |
| -------------------------------------------- | -------------------------------------------------------------- |
| Stand it up or tear it down                  | [DEPLOY.md](DEPLOY.md)                                         |
| Present it                                   | [DEMO.md](DEMO.md)                                             |
| Reuse a building block, with its DDL         | [REFERENCE.md](REFERENCE.md)                                   |
| Understand why it is shaped this way         | [DESIGN.md](DESIGN.md)                                         |
| Explain the pattern to a DBA                 | [docs/ai-data-gateway.md](docs/ai-data-gateway.md)             |
| Fix something                                | [docs/troubleshooting.md](docs/troubleshooting.md)             |
| Find a doc by error message                  | [docs/README.md](docs/README.md)                               |
| See what is not built                        | [BACKLOG.md](BACKLOG.md)                                       |

## Oracle references

- [Use Live AI Hub for Select AI NL2SQL](https://docs.oracle.com/en/database/oracle/oracle-database/26/selai/select-ai-sidecar-databases.html),
  the Select AI User's Guide page that defines the pattern.
- [Use Live AI Hub for Select AI NL2SQL](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/select-ai-dblinks.html),
  the same page in the ADB Serverless docs, with the supported external sources.
- [Select AI and Select AI Agent Capability Matrix](https://docs.oracle.com/pls/topic/lookup?ctx=en/cloud/paas/autonomous-database/serverless/adbsb&id=SAICM-GUID-163B5E15-03DE-437B-9570-03689ED7E1A8),
  which feature runs on which database version.
