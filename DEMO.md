# Demo

The six screens in presentation order. Each section has a **headline**, the
talking points, and a **show** line naming the screen to flip to.

---

## Part 1 — The argument

### The problem

**Headline:** AI-powered attacks are landing on AI-less defences.

- Synthetic identities, deepfake voice, credential stuffing, transaction
  patterns tuned by adversaries with LLMs.
- Defences need the same generation of tooling: vector search, NL2SQL, agents.
- Most enterprise data still sits on Oracle 19c or older. A multi-year
  migration is the wrong gate for shipping AI features now.

### The shift

**Headline:** Bring AI to the data, not the data to the AI.

- Copying data into a separate AI stack means a new pipeline, new copies, new
  governance and attack surface.
- Leave the data where it is. The database becomes the AI runtime: SQL,
  vectors, RAG and agents over the same governed data.

### The pattern

**Headline:** Attach an AI Data Gateway alongside production.

- One Autonomous AI Database 26ai instance, bolted on next to the production
  databases, reaching them through `DB_LINK` views.
- Stays: the application, its connections, the production databases, their
  lifecycle. Added: the gateway. The application only changes where it opts
  in to an AI feature.
- A stepping stone, not an end state. When production moves to 26ai the
  gateway folds in or stays as a dedicated AI tier. No rewrite either way.
- Oracle's name in the docs is **Live AI Hub**, formerly AI Proxy Database. This repo says
  **AI Data Gateway** because that is what the audience hears.

**Show:** the README diagram.

### Deployability

**Headline:** Autonomous is the easy on-ramp. On-prem ships the same pieces.

- Autonomous AI Database 26ai: managed credentials, zero install, minutes.
- Oracle AI Database 26ai went GA on-prem in January 2026 with Select AI, the
  Live AI Hub, the agent framework and hybrid vector indexes.
- NL2SQL and the agent framework also run on Oracle Database 19c (19.30 or
  later). Only RAG and the vector index need 26ai.
- Cloud-only conveniences (managed credentials, Cloud Links, Table Hyperlinks)
  are replaced on-prem by the classic Database Gateway and Database Links.

---

## Part 2 — The six screens

One banking dataset: customers, accounts, branches, transactions (Oracle),
policies and rules (PostgreSQL), support tickets (MongoDB).

### `/risk` — Risk Dashboard

![Risk Dashboard screenshot](images/risk.png)

**Headline:** What a compliance officer sees today, no AI in the loop.

- Built from the production databases only. KPI strip (KYC attention, frozen
  accounts, high-risk customers, sub-CTR activity, decline velocity, open
  HIGH tickets) and five chart cards.
- Every card cites rule codes (`R-AML-005`, `R-OFAC-001`, …) and policy codes
  (`P-CTR-01`, `P-KYC-01`, …), so it reads without a translator.
- The human counterpart to `/agents`: the same patterns the agents narrate.

**Show:** `/risk` live.

### `/fraud` — Fraud Dashboard

![Fraud Dashboard screenshot](images/fraud.png)

**Headline:** Pattern-level fraud via SQL Property Graph.

`banking_graph` on the gateway models accounts as vertices and transfers as
edges. Three `GRAPH_TABLE (banking_graph MATCH ...)` queries, four cards:

1. **Round-trip cycles**: A→B→C→A loops with similar amounts in a tight
   window, a classic layering pattern. Rendered as an inline triangle.
2. **Fan-out**: one source pushing funds to five or more destinations in a
   short window. Account takeover or money-mule activity.
3. **Structuring**: three or more transfers in the $8,000–$9,999 band summing
   to $25,000 or more. The graph counterpart to the sub-CTR signal on `/risk`.
4. **Cross-border wires** by destination country, with OFAC jurisdictions
   flagged under `R-OFAC-001` / `P-OFAC-01`.

The graph lives on the gateway because production `transactions` is a V1
blockchain table, which cannot gain columns, and no blockchain table allows
the `UPDATE` that would fill the source and destination columns an edge table
needs.

**Show:** `/fraud` live.

### `/app` — Current System

![Current System screenshot](images/current-app.png)

**Headline:** What the application sees today.

- Direct JDBC/Mongo connections to each production database. Five cards, one
  per table, each with a wall-clock latency badge measured at the backend.
- One click fans out into five parallel requests. This is the baseline.

**Show:** `/app` live, click once and let the cards fill in.

### `/ai-data-gateway` — federated via the gateway

![AI Data Gateway screenshot](images/federated.png)

**Headline:** Same data, same cards, now routed through the gateway.

- Every query goes through the gateway's `DB_LINK` views. The badges show the
  federated hop's cost; compare with `/app` side by side.
- The `support_tickets` card reads "not available": MongoDB is not federated.
  See [`docs/known-limitation-mongodb-federation.md`](docs/known-limitation-mongodb-federation.md).

**Show:** `/ai-data-gateway` live, compare badges to `/app`.

### `/agents` — Select AI Agent framework

![Select AI Agent framework screenshot](images/agents.png)

**Headline:** Four agents collaborating inside the database.

One `DBMS_CLOUD_AI_AGENT.RUN_TEAM` call. The gateway plans the work, calls OCI
Generative AI per agent, runs the SQL and RAG tools against the `V_BNK_*`
views, and returns the answer plus an execution trace.

`BANKING_INVESTIGATION_TEAM`, sequential:

| #   | Agent                   | Profile                     | Tools                                        | Reads from                                                              |
| --- | ----------------------- | --------------------------- | -------------------------------------------- | ----------------------------------------------------------------------- |
| 1   | `TRANSACTION_ANALYST`   | `BANKING_NL2SQL_TXN`        | `TXN_SQL_TOOL`                               | `V_BNK_CUSTOMERS`, `V_BNK_ACCOUNTS`, `V_BNK_TRANSACTIONS`, `V_BNK_BRANCHES` |
| 2   | `COMPLIANCE_OFFICER`    | `BANKING_NL2SQL_COMPLIANCE` | `COMPLIANCE_SQL_TOOL`, `COMPLIANCE_RAG_TOOL` | `V_BNK_POLICIES`, `V_BNK_RULES`, `BANKING_POLICY_INDEX` (5 policy docs) |
| 3   | `CUSTOMER_CARE_LIAISON` | `BANKING_NL2SQL_CARE`       | `CARE_SQL_TOOL`                              | `V_BNK_CUSTOMERS`                                                       |
| 4   | `CASE_SYNTHESIZER`      | `BANKING_CHAT`              | none, pure LLM reasoning                     | The other agents' outputs                                               |

Five demo questions, clickable on the page, each reaching a different mix of
agents and tools:

1. _Are there any suspicious patterns on Carol Diaz's accounts this month?_
2. _Bob Chen disputed a $230 charge — what should we do?_
3. _Summarise Alice Morgan's risk profile._
4. _Why is Jamal Reed's checking account frozen?_
5. _What policies apply to international wires above $10K?_

**Show:** `/agents` live, run one question, expand the trace.

### `/measurements` — direct vs federated

![Measurements dashboard screenshot](images/measurements.png)

**Headline:** How much does the federated path cost? Here is the data.

- One JDBC/Mongo call per measurement, timed at the backend boundary. HTTP,
  JSON and the measurement INSERT are outside the timed region.
- Rows persist in `QUERY_MEASUREMENTS` on the gateway: `query_id`, `route`,
  `elapsed_ms`, `rows_returned`, `success`, `run_id`, `measured_at`.
- The table shows `n`, mean and p95 per route per query, and `Δ mean (ms)` as
  federated minus direct. The chart shows the spread. "Trim outliers (IQR)"
  is on by default; without it, warm-up runs of 5–7 s flatten the boxes.

**Show:** `/measurements` live.

---

## Part 3 — Closing

### Banking is the demo. The pattern travels.

- **Changes per industry:** the data model (claims, EHRs, telco CDRs, retail
  orders), the policies and rules (HIPAA, GDPR, PCI-DSS), the agent roles
  (Claims Examiner, Clinician, Network Ops, Buyer).
- **Stays the same:** production stores unchanged, gateway federates, vector
  and agents on top.
- [`REFERENCE.md`](REFERENCE.md) has the DDL for each building block and what
  to swap.

### Ship AI now. Migrate on your own clock.

- No big-bang re-platform, no parallel rewrite, no application freeze.
- Closes the "attackers have AI, defenders don't" window today, on data you
  already have.
