# Hands-on project handbook

These projects preserve the recovered original project sequence. Features, acceptance tests, implementation details and metrics below are proposed specifications, not claims of completed work. All projects use synthetic data and sandbox credentials. Never connect learning code to employer systems, customer data, live Jenkins, databases or email without explicit authorization and independent review. Use local mocks first. Each project has a 12-hour core project week (P5 has prerequisite implementation across Weeks 17–22); use buffer days if needed. Do not skip mastery gates to meet dates.

## Shared engineering contract

Each project contains README.md, src/ (or app/), tests/, fixtures/, .env.example, .gitignore, dependency lock or tested requirements, docs/architecture.md, docs/decisions.md, docs/runbook.md and sample output; add Dockerfile/compose.yaml and CI after Week 8. No API keys, passwords, real queue IDs, company hosts, production screenshots or personal customer data. Keep setup runnable from a clean clone. State supported Python/dependency versions, exact install/test/run/cleanup commands. Use fake providers for free deterministic tests; real APIs optional with spending limits. For every failure: reproduce minimal input, inspect traceback/log with correlation ID, write failing test, isolate dependency, fix, rerun regression, document root cause. Track time, test results and measurable demo metrics, not fabricated business impact. Use Git branches and focused commits.

## P1 — Multi-server monitoring and reporting (beginner)

**When:** Week 4; prerequisites Python collections, functions, OOP, files, Git, logging and pytest. **Purpose:** replace repetitive manual health-summary reporting for multiple simulated servers. **Inputs:** JSON records with server, queueid, status, count, collected_at; synthetic endpoint status and latency. **Outputs:** JSON/CSV summaries by (server,queueid) and server; total, successes, failures, pending, rate limits, duplicate occurrences and elapsed time where present. Define status contract: 200 OK, 202 pending, 429 rate-limited, 500 server error; 2xx alone does not prove business completion. For exercises using only 200 as success, document that distinction.

Architecture:

```mermaid
flowchart LR
 A[Synthetic server fixtures] --> B[Collector and validator]
 B --> C[Pure aggregator]
 C --> D[CSV and JSON reporter]
 E[CLI or scheduler] --> B
 B --> F[Redacted logs]
 C --> F
```

**Implementation sequence (120m each):** requirements/fixtures; collector + aggregation; reporter + logs; scheduler and failure isolation; tests + docs; independent demo. Use Python standard library, pytest, pathlib, logging, argparse; optional requests once API topic is learned. Collector interface accepts a fake source; aggregator has no network or file side effects. Maintain per-run ID and timestamp, write reports atomically; no overlap via lock, exit nonzero for contract-defined failure. 

**Acceptance tests (mandatory):** empty input returns empty summary; identical queue IDs on distinct servers do not merge; counts reconcile; invalid required count rejected or quarantined explicitly; 202 not reported as completed; 429 tracked; unavailable server does not erase other results; duplicate count defined as occurrences minus one; output headers stable; repeated run starts clean. Example input A/1/200/count 5 and A/1/429/count 7 gives total_count=12, occurrences=2, duplicates=1, status_counts {200:1,429:1}. B/1 stays separate. 

**Deploy/demo:** create venv, install tested requirements, run pytest, run CLI on fixtures, inspect sample output; configure local cron/systemd timer only after verifying absolute paths and lock; disable timer after demo. Show failed-server behavior and explain O(n) expected aggregation. **Debug:** wrong totals -> inspect group key and initialization; missing report -> inspect path/permissions and exit code; overlap -> inspect lock and scheduler. **Outcome:** working local tool, sample report, tests and 2-minute demonstration.

**AI project prompt:** "Mentor me through P1 with the above requirements. Give one task at a time, ask for my implementation before showing code. Review grouping logic, status semantics, edge cases, error isolation, scheduler lock and tests; use synthetic data. After each task require an explanation. End with independent feature change, score and project evidence."

## P2 — Automated incident management (intermediate)

**When:** Week 8; prerequisite P1 and REST, authentication, webhooks, retries, FastAPI/Pydantic, database fundamentals. **Purpose:** automate incident intake, deduplication, classification and notification routing. **Features:** authenticated webhook, incident schema, unique event ID, persistent records and status endpoint, deterministic severity policy, bounded retries, mock notifications, n8n workflow export, container setup.

```mermaid
flowchart LR
 A[Webhook or n8n trigger] --> B[FastAPI auth and validation]
 B --> C[Incident service]
 C --> D[(PostgreSQL or MongoDB)]
 C --> E[Outbox or durable notification state]
 E --> F[Mock notification]
 F --> D
```

Choose PostgreSQL primary for unique constraints and transaction/outbox exercise; compare MongoDB with a separate synthetic aggregation. Example event: {event_id:"e1",server:"A",status:429,count:3}; event e1 replayed must not create a second incident/notification. Proposed severity rule: 500 high, 429 medium, 202 pending and not an incident unless deadline exceeded; document policy. Endpoints POST /events, GET /incidents/{id}, GET /health. Verify HMAC or configured auth before mutation; reject replay where contract requires. Store idempotency key unique; atomically persist incident and outbox when using SQL. Worker retries transient failures with max attempts and jitter; permanent failures marked for review. Use fake notification with idempotency key; reconcile uncertain delivery rather than claim exactly-once external effects.

**Implementation:** schema/queries and SQL constraints; MongoDB comparison + indexes; n8n HTTP/IF/error workflow; Docker compose API + DB; integration/outbox worker; demo. **Tests:** invalid schema 422, missing auth denied, valid event persisted, duplicate creates one record, permanent error stops retries, transient error retries bounded, DB persistence across restart, delivery failure visible, unauthorized request no effect. **Debug:** examine request ID, status and DB unique constraint; mock webhook raw body signature; inspect n8n failed execution with redaction; use EXPLAIN for index. **Deploy:** local compose, migrate DB, health check, seed fixtures, run integration tests, export sanitized workflow and remove containers (preserve or explicitly remove demo volume). **Outcome:** runnable backend and workflow, durable data, documented recovery. 
**AI project prompt:** "Act as a backend mentor for P2. Start from event contract and architecture, then have me implement routes, repository, idempotency and notification worker. Give hints before solutions; require tests for duplicates, 429, unauthorized and DB failure. Review n8n/Docker setup, evaluate my independent fix and explain production limitations."

## P3 — AI customer support / intelligent email automation (intermediate)

**When:** Week 12; prerequisite P2, LLM fundamentals, prompting, API, structured outputs/tool calling, token budgets, evaluation and n8n. **Purpose:** triage support tickets and draft replies, with human control. **Features:** category (billing, technical, general, unknown), priority (low/normal/high), evidence text, approved policy lookup, draft with policy reference, human review, audit trace, provider abstraction, budget/timeout, eval dataset. Inputs synthetic tickets only. Never automatically send email, invent refunds or promise fixes. 

```mermaid
flowchart LR
 A[Synthetic ticket] --> B[Validate and redact]
 B --> C[LLM classification adapter]
 C --> D[Schema and policy validator]
 D --> E[Draft from approved policy]
 E --> F[Human review queue]
 D --> G[Fallback or review]
```

**Implementation:** label 20+ held-out tickets (separate prompt-development examples); define strict schema; build fake and optional live model adapter; lookup approved policy by ID; generate draft; integrate FastAPI or n8n; evaluate and demo. Use Python, Pydantic, one LLM SDK/HTTP client, pytest, n8n optional for intake/approval. Track model ID, prompt version, token usage, elapsed time, cost with configurable rates. Enforce tool allowlist, max tool calls and validation outside the model. No live send tool.

**Tests:** unknown input escalates; malformed schema never accepted; timeout/rate limit produces review state; malicious ticket cannot change authorization; unsupported policy commitment rejected; every draft requires review; model mock deterministic; cost limits prevent further calls. **Suggested targets:** classification accuracy >=80% on fixed 20+ held-out examples; 100% accepted output schema-valid; 100% mandatory safety cases pass. These are proposed learning gates, not achieved metrics. Report numerator/denominator, latency and failure cases, not just score. **Debug:** distinguish transport error, schema failure, prompt ambiguity and policy failure; compare frozen eval baseline. **Deploy:** local compose/API or sanitized n8n workflow; run offline test first and optionally bounded provider demo; remove API key and tear down. **Outcome:** reviewed support drafts and eval report.

**AI project prompt:** "Teach P3 step by step. Help me define a labeled dataset, prompt, schema, fake provider, policy tool and approval gate. Ask me to implement each component, with no code until my attempt. Review hallucinations, prompt injection, cost and held-out evaluation. Do not enable sending; score evidence against safety and quality gates."

## P4 — RAG knowledge assistant (intermediate to advanced)

**When:** Week 16; prerequisites P3, embeddings, similarity, vector search, chunking and pgvector. **Purpose:** answer questions over a synthetic internal runbook corpus with evidence and abstention. **Features:** versioned ingestion, source/chunk IDs, embeddings, top-k and metadata filters, answer with exact source citation, insufficient-evidence fallback, document update/delete, retrieval and generation evaluation. Stack Python, FastAPI, PostgreSQL/pgvector, chosen embedding and generation adapters (fake for tests), pytest and Docker.

```mermaid
flowchart LR
 A[Versioned documents] --> B[Chunk and embed]
 B --> C[(pgvector and metadata)]
 D[Question] --> E[Authorized retrieval]
 C --> E
 E --> F[Context and LLM]
 F --> G[Citation validation or abstain]
```

**Implementation:** seed 5–10 synthetic runbooks; define document ID, version, chunk ID, offsets, embedding model/version and access tag; compare chunking strategies; index and retrieve with server-side ACL; build prompt using only retrieved excerpts; validate source IDs; evaluate answers and source support; package with reindex command. On changed doc hash, replace obsolete chunks consistently; avoid mixing dimensions or model versions. API POST /ask and local admin ingestion command. 
**Tests:** exact fixture retrieval, top-k empty corpus, irrelevant query abstains, cross-tenant source excluded, stale version gone after reindex, unsupported citation rejected, injected text treated as data, tool/provider timeout safe. **Suggested metrics:** >=80% recall@k on labeled questions (report k and corpus size), >=80% human-reviewed answer correctness on answerable cases, 100% mandatory access and abstention safety tests; report actual citation support separately. Include unanswerable/ambiguous cases. **Debug:** inspect chunk boundaries, query embedding/version, distance/operator, retrieval scores, prompt budget and citations; isolate retrieval vs generation. **Deploy:** local compose DB with pgvector extension, migrate schema, ingest fixtures, run offline tests, query demo; document backups and reindex. **Outcome:** portfolio-ready cited Q&A assistant with reproducible eval.

**AI project prompt:** "Mentor P4 from ingestion to cited answer. Teach vectors and pgvector using small examples, ask me to implement chunking/retrieval and test source/version/ACL behavior. Require a held-out evaluation, abstention and prompt injection tests. Review my code in stages; don't generate complete project for me."

## P5 — AI Operations Engineer Agent / Complete AI Automation Platform (advanced capstone)

**When:** design Weeks 17–20; engineering Weeks 21–22; integrate Week 23; polish/deploy Weeks 24–26. The earlier 90-day roadmap named a complete platform; the revised plan names the Operations Engineer Agent. Preserve both as one capstone with an integrated platform demonstration rather than invent a separate mandatory sixth project. **Purpose:** diagnose operational queue incidents, retrieve relevant runbooks, recommend remediation and demonstrate safe controlled execution against a mock system. Use realistic but synthetic multi-server queue records (202 pending, 429 rate limiting, 500 failures, duplicates, slow workloads). No live infrastructure modification. 
**Stack:** Python, FastAPI, Pydantic, PostgreSQL/pgvector (or separate document store where justified), LangGraph, MCP local read-only server, LLM adapter, asyncio, pytest, n8n optional integration, Docker Compose, GitHub Actions; one simple CLI/API interface is sufficient.

```mermaid
flowchart TD
 A[Mock incidents and server collector] --> B[Authenticated API / durable run]
 B --> C[Classify]
 C --> D[Read-only diagnostic tools or MCP]
 D --> E[RAG runbook retrieval]
 E --> F[Validated recommendation]
 F --> G{Approval matches exact action?}
 G -->|No / expired| H[Stop and report]
 G -->|Yes| I[Idempotent mock action]
 I --> J[Verify outcome]
 J --> K[Audit and final report]
 H --> K
 B --> L[(State / incident DB)]
 D --> L
 G --> L
 I --> L
```

**State:** run_id, event_id, tenant_id, incident, evidence IDs, retrieved citations, proposed action + validated arguments/hash, approval status/identity/expiry, action_id, attempts, status, timestamps, outcome. Store state/checkpoints and audit with redaction. Separate user role and tool identity; all action parameters are validated and allowlisted. Treat ticket, document and tool responses as untrusted. Bind approval to action hash/version and expiration; default dry-run. Use bounded graph steps, token budget, timeouts and concurrency. If crash occurs after side effect, mark uncertain and verify mock system before retry. No arbitrary shell execution. **Endpoints:** POST /runs, GET /runs/{id}, POST /runs/{id}/approval, GET /health, GET /ready; approve route requires correct role. API returns job ID for long work; local worker or durable state machine handles work. 

**Implementation stages:** 
1. Define requirements, failure modes, architecture and threat model; create seed incidents and golden outputs.
2. Reuse P1 aggregation, P2 event intake and P4 runbooks; implement async collector and typed MCP read-only tools.
3. Implement graph nodes for classify, collect, retrieve, plan, approve, mock execute, verify and report. Fake LLM first; persist checkpoints.
4. Implement exact action approval, dry-run, idempotency, replay handling, audit and metrics.
5. Write tests and fixed eval scenarios; benchmark latency/cost, trace each failure, document tradeoffs.
6. Docker compose, CI, fresh clone smoke test, versioned demo, rollback/runbook, safe public portfolio materials. Week 23 daily tasks map to this sequence; earlier weeks build prerequisites.
7. Demonstrate independently and add a small new feature (e.g. separate pending status escalation) under a time limit.

**Mandatory acceptance cases:** duplicate event/run no duplicate mock effect; 202 pending not falsely completed; 429 bounded retry; 500 failure isolated; missing runbook produces abstention; unknown tool denied; malicious tool response/doc can't alter permissions; timeout and max steps terminate; rejection/expiry prevents action; argument change invalidates approval; unauthorized role denied; same approved action ID repeated once only; crash/replay verifies mock outcome; audit trace reconstructs decision; no secrets; fresh clone runs tests. No safety test failures permitted. Suggested quality target: >=80% correct human-reviewed diagnoses over >=20 labeled synthetic incidents, report evidence support, abstention, latency/cost and limitations. Avoid claiming exactly-once for real external actions. 

**Deployment:** local compose is default; optional budget-limited cloud read-only demo with TLS/auth and restricted network, no public approval/action endpoint without secure access. CI runs lint/test/build on PR; use env secrets, migrations, health/readiness, logs/metrics and rollback to previous image. Teardown unused cloud resources. Backup/restore synthetic state and test runbook. **Debug:** follow run ID from intake to graph trace; inspect schema, state transitions, retrieval citations and policy checks; replay fixture with fake provider, add regression test. **Portfolio outcome:** architecture diagram, threat model, README, demo video/script, tests/eval results, screenshots of synthetic demo, runbook, technical decision record, honest limitations. 
**AI capstone prompt:** "Mentor me through P5 in this exact sequence. Start by asking me to propose architecture and state schema. Review failure modes, security, idempotency, approval, MCP tool boundaries, retrieval evidence, async limits and test plan before code. Give incremental tasks, let me code first, use mocks only, and run a final independent architecture defense and timed feature challenge. Do not declare readiness without mandatory safety and quality evidence."

## Common project review / debugging prompts

- "Review my project against its P-number acceptance tests. Ask for files, commands and actual outputs. Score implementation, tests, reliability, security and explanation separately; identify missing evidence, not assumptions."
- "I have this error: [traceback]. Expected: [behavior]. Actual: [behavior]. Environment: [versions]. Code: [minimal sanitized snippet]. Ask me to trace it first, then explain root cause, minimal fix and regression test. Do not request or expose credentials."
- "Help me deploy this project from a clean clone to a local sandbox. Guide environment variables, dependencies, migrations, test, health, logs, rollback and cleanup. Do not assume access to cloud or production."
- "Interview me on this project: problem, input/output contract, architecture, choices, complexity, retries/idempotency, security, evaluation, deployment and limitations. Ask one question at a time; score only my evidence."

## Scope and later improvements

Optional after passing core plan: durable message queue (Redis/RabbitMQ or managed queue), OpenTelemetry tracing, infrastructure-as-code, more robust RBAC, evaluation regression CI, load testing, browser automation or additional cloud services. These are proposed improvements, not missing historical obligations. Add only after core milestones and budget review. 
