# Phase 6 — Day-by-day guided practice

[Home](../README.md) · [Roadmap](../roadmap/phase-6.md) · [Concept labs](phase-6-labs.md)

New study cards, not completed sessions. Examples are illustrative; use local synthetic data and authorized sandbox environments. Attempt before revealing answers.

## Day 121 — Sync vs async

**Understand:** Synchronous calls block their caller; async lets other coroutines run during awaitable I/O. CPU-heavy work still needs a different strategy.

**Trace this example:**

```text
sequential: await fetch(a); await fetch(b); concurrent: await gather(fetch(a),fetch(b))
```

**Your independent exercise:** Use fake 0.1-second sleeps and compare sequential and concurrent elapsed time; explain limitations.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Concurrent independent waits may overlap; measure actual elapsed time. Never use blocking sleep inside async functions.

</details>

---

## Day 122 — asyncio tasks

**Understand:** Asyncio tasks schedule coroutines; gather collects results. Handle cancellation and errors explicitly.

**Trace this example:**

```text
async def worker(i):
    await asyncio.sleep(0.01)
    return i
```

**Your independent exercise:** Run three fake workers, simulate one error and cancellation; observe gather and task cleanup.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Results preserve argument order for gather; failure policy explicit; ensure outstanding tasks are awaited/cancelled.

</details>

---

## Day 123 — Async HTTP

**Understand:** Async HTTP clients reuse connections; specify timeouts, close client and validate responses.

**Trace this example:**

```text
async with httpx.AsyncClient(timeout=5) as client:
    r=await client.get(url)
```

**Your independent exercise:** Use mock transport for three endpoint requests; test timeout, 429 and invalid JSON.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Responses normalized with endpoint ID; client closed; no unbounded retries or real credentials.

</details>

---

## Day 124 — Concurrency control

**Understand:** Concurrency limits protect dependencies and memory. Semaphores bound in-flight tasks, not requests per time unit.

**Trace this example:**

```text
sem=asyncio.Semaphore(3)
async with sem: await fetch()
```

**Your independent exercise:** Process 12 fake tasks; instrument in-flight count and enforce max 3; explain rate limiting separately.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Peak concurrency ≤3; no leaked semaphore on failure. Add separate rate policy when needed.

</details>

---

## Day 125 — Async monitoring exercise

**Understand:** Async monitoring collects independent endpoint observations with clear deadlines and partial results.

**Trace this example:**

```text
collect(A,B,C)→{A:ok,B:timeout,C:ok}
```

**Your independent exercise:** Build bounded collector for synthetic endpoints; one timeout and one malformed result; preserve successful results.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

2 successes, explicit error for failed endpoint; total time bounded, no silent zero metrics.

</details>

---

## Day 126 — Week 21 assessment

**Understand:** Assessment tests async design, cancellation, bounded concurrency and reliability.

**Trace this example:**

```text
10 mocked endpoints, max concurrency 2, one fails.
```

**Your independent exercise:** Implement collector with per-call timeout, error records, tests and measured concurrency.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Never >2 active calls; failed endpoint explicit; all tasks cleaned up. Apply weekly rubric.

</details>

---

## Day 127 — Container packaging

**Understand:** Container packaging makes dependencies and entry point reproducible; minimize context and run with appropriate privileges.

**Trace this example:**

```text
Dockerfile + .dockerignore + pinned requirements + entrypoint
```

**Your independent exercise:** Containerize a small local service; run health check and inspect logs; exclude .env and test artifacts.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Rebuildable image, working health check, no secrets copied, explicit port mapping. Document actual commands.

</details>

---

## Day 128 — Configuration and CI

**Understand:** Configuration separates environment-specific values from code; CI runs deterministic tests on changes.

**Trace this example:**

```text
CI: checkout→setup Python→install pinned deps→pytest→lint
```

**Your independent exercise:** Write workflow for local fixture tests, missing config validation and sample env; simulate failure locally.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Failing test fails pipeline; secrets not required for unit tests; no automatic production deployment.

</details>

---

## Day 129 — Production deployment basics

**Understand:** Deployment basics include process lifecycle, TLS/access boundaries, health checks and rollback plan.

**Trace this example:**

```text
client→reverse proxy→app→database; readiness checks dependencies
```

**Your independent exercise:** Design local staging deployment and document start/stop, config, ports, access and health/readiness.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

App health and dependency readiness distinguished; credentials external; avoid exposing unauthenticated admin endpoint.

</details>

---

## Day 130 — Observability

**Understand:** Observability uses structured logs, metrics and traces. Correlation ID links work across services.

**Trace this example:**

```text
{run_id:'r1',event:'fetch_failed',duration_ms:120,error:'timeout'}
```

**Your independent exercise:** Instrument synthetic workflow with counts, latency and failures; create a failure report.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Logs correlate run and stage; error rate denominator explicit; no raw credentials/PII. Measure actual latency.

</details>

---

## Day 131 — Reliability and rollback

**Understand:** Reliability includes timeouts, bounded retries, backups and tested rollback. Rollback may need schema compatibility.

**Trace this example:**

```text
deploy v2→health fails→restore v1→verify
```

**Your independent exercise:** Simulate bad release in local environment; restore previous version and test service/data compatibility.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Previous version returns expected health; no duplicate effects; document recovery and data limitations.

</details>

---

## Day 132 — Week 22 assessment

**Understand:** Assessment checks deployability, test automation, monitoring and failure recovery.

**Trace this example:**

```text
Service v2 has invalid configuration and one dependency timeout.
```

**Your independent exercise:** Package local service, test startup failure, add observable error path and rehearse rollback.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

CI tests deterministic, no secrets, rollback verified; explain health vs readiness. Apply rubric.

</details>

---

## Day 133 — Capstone requirements

**Understand:** Capstone requirements define actual user problem, scope, inputs, acceptance tests and risk boundaries.

**Trace this example:**

```text
Synthetic queue incident→evidence-backed report→proposed action→human review
```

**Your independent exercise:** Write requirement list, architecture, data model, non-goals and safety test plan for P5.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Read-only diagnostics by default; approval-bound simulated writes only; acceptance criteria measurable.

</details>

---

## Day 134 — Collectors and retrieval

**Understand:** Collectors and retrieval provide normalized facts and authorized runbook context; keep source IDs and freshness.

**Trace this example:**

```text
queue metrics→normalized observation; runbook query→authorized chunks
```

**Your independent exercise:** Integrate mock collector, storage and RAG over synthetic runbooks; test stale/missing observations.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Provenance visible; no invented facts; missing evidence triggers abstention/review.

</details>

---

## Day 135 — Agent graph

**Understand:** Agent graph coordinates diagnose, retrieve, propose, review and report. Keep execution policy deterministic.

**Trace this example:**

```text
ingest→diagnose→retrieve→propose→approval?→mock execute→audit
```

**Your independent exercise:** Implement bounded state graph with fake model and tools; test changed/expired approvals and restart.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Only approved exact simulated action allowed; routes end; audit links run and proposal.

</details>

---

## Day 136 — Integration and safety tests

**Understand:** Integration tests check cross-component contracts and adversarial cases, not just happy path.

**Trace this example:**

```text
cases: duplicate event, injection, timeout, wrong tenant, expired approval
```

**Your independent exercise:** Create capstone fixture matrix; run end-to-end with fake providers and storage, inspect trace.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

All mandatory safety cases pass; failures explicit; no external infrastructure action. Record actual test output.

</details>

---

## Day 137 — Capstone deployment/demo

**Understand:** Capstone demo must be reproducible with sanitized data, pinned versions and evidence.

**Trace this example:**

```text
git clone→configure sample env→run tests→start demo→replay fixture
```

**Your independent exercise:** Prepare local demo script and walkthrough showing benign and unsafe case; include rollback instructions.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Clean setup works, review policy visible, screenshots contain no sensitive data; document measured limits.

</details>

---

## Day 138 — Capstone milestone

**Understand:** Capstone milestone checks independent ownership and defense of architecture choices.

**Trace this example:**

```text
Variant: add new incident subtype and a safe diagnostic tool.
```

**Your independent exercise:** Demo P5, implement variant independently, explain latency, retrieval, review, audit and limitations.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Safety gates mandatory; score ≥80 and independence ≥14/20; if not met, create remediation plan.

</details>

---

## Day 139 — Portfolio inventory

**Understand:** A portfolio inventory distinguishes planned, implemented and tested work. Evidence matters more than number of repositories.

**Trace this example:**

```text
P1–P5: status, demo, tests, README, architecture, measured outcome
```

**Your independent exercise:** Audit each project and list missing artifacts; choose strongest 2–3 for featured work.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

No claim of completion without evidence; prioritize reproducibility and technical decisions.

</details>

---

## Day 140 — Cloud basics

**Understand:** Cloud basics cover compute, storage, networking, identity, managed services and cost controls.

**Trace this example:**

```text
app on VM/container→managed DB; IAM restricts resources
```

**Your independent exercise:** Map local capstone to a hypothetical cloud architecture and estimate resource categories, risks and cost controls.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Explicit IAM, firewall/TLS, secrets, backups, budgets. Do not provision paid services unless approved.

</details>

---

## Day 141 — Deploy portfolio demo

**Understand:** A portfolio deployment should be safe, demo-only and observable, with fake data and minimal credentials.

**Trace this example:**

```text
local Docker demo or sandbox staging URL; no live write access
```

**Your independent exercise:** Choose local or authorized sandbox deployment; test health and one demo request; write stop/cleanup steps.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Reproducible evidence and access limits; no exposed keys or uncontrolled cost. Local deployment acceptable.

</details>

---

## Day 142 — Demo and documentation

**Understand:** Good documentation explains problem, architecture, setup, tests, demo, tradeoffs and limitations.

**Trace this example:**

```text
README headings: problem→design→run→test→demo→known limits
```

**Your independent exercise:** Revise P5 README and create 3-minute demo narrative; ask another person/clean environment to follow steps if possible.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Setup instructions accurate, examples match demo, outcomes backed by evidence, gaps acknowledged.

</details>

---

## Day 143 — Independent portfolio enhancement

**Understand:** Independent enhancement demonstrates you can change an existing system without guidance.

**Trace this example:**

```text
Variant: add configurable max retry budget and observability metric.
```

**Your independent exercise:** Choose one portfolio improvement, implement and test independently; write rationale and rollback.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Change meets acceptance criteria, tests regressions, explains complexity/impact. No invented results.

</details>

---

## Day 144 — Week 24 assessment

**Understand:** Assessment checks portfolio readiness, reproducibility and ownership of independent change.

**Trace this example:**

```text
Review P1–P5 inventory; select P5 and one earlier project.
```

**Your independent exercise:** Present clean setup/demo, tests, architecture and independent enhancement; answer tradeoff questions.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Evidence complete, no unsupported claims, score rubric. Missing deployment can be local demonstration with clear scope.

</details>

---

## Day 145 — System design fundamentals

**Understand:** System design starts from requirements, estimates, components, failure modes and tradeoffs before selecting tools.

**Trace this example:**

```text
10k events/day→queue→workers→DB→review dashboard
```

**Your independent exercise:** Design incident triage at specified load; estimate average vs burst, storage and reliability needs.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Average ~0.116 events/sec; burst assumptions separate; justify queue, idempotency and storage.

</details>

---

## Day 146 — Automation design interview

**Understand:** Automation design interviews test triggers, inputs, validation, effects, retries, idempotency and monitoring.

**Trace this example:**

```text
Webhook→validate→dedupe→process→persist→notify/review
```

**Your independent exercise:** Design a workflow for duplicate delivery and a failing dependency; discuss ambiguous outcome after timeout.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Use durable event ID, bounded retry, reconciliation and failure queue/review; no blind retry of uncertain write.

</details>

---

## Day 147 — AI system design interview

**Understand:** AI system design interviews test model choice, RAG, evaluation, cost, security and human control.

**Trace this example:**

```text
question→authorized retrieval→LLM→citation validation→review
```

**Your independent exercise:** Design support assistant for 1k queries/day, estimate configurable token budget, define metrics and injection defenses.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Separate retrieval/answer metrics, abstain when unsupported, validate tools and access, human review for effects.

</details>

---

## Day 148 — Resume writing

**Understand:** Resume bullets should be truthful, action-oriented and evidence-backed; separate professional experience from personal projects.

**Trace this example:**

```text
Built [system] using [tools]; verified [measured result] via [tests].
```

**Your independent exercise:** Draft 4 bullets from actual work/portfolio and identify which claims need evidence; tailor to a role.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

No fabricated scale or outcome; use measured or qualitative verified results; mark learning projects accurately.

</details>

---

## Day 149 — LinkedIn and project storytelling

**Understand:** LinkedIn/project storytelling explains problem, approach, decisions, outcomes and lessons. Avoid sharing company-sensitive details.

**Trace this example:**

```text
Problem→constraint→solution→verified result→tradeoff
```

**Your independent exercise:** Create headline, about summary and a project post based on sanitized demo; prepare 90-second pitch.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Clear AI automation positioning, credible proof, no private operational data or fake metrics.

</details>

---

## Day 150 — Week 25 mock assessment

**Understand:** Mock assessment combines design, debugging, project explanation and communication under timebox.

**Trace this example:**

```text
30m coding, 30m design, 30m project defense, 30m feedback
```

**Your independent exercise:** Complete mock interview using unseen exercises; score each category and identify top 3 gaps.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Record rubric and mistakes; repeat weak topics; do not count guided answers as independent.

</details>

---

## Day 151 — Independent Python/SQL interview

**Understand:** Python/SQL interview practice uses correct, tested solutions and explicit complexity reasoning.

**Trace this example:**

```text
SQL: GROUP BY server; Python: dedupe events by stable key
```

**Your independent exercise:** Solve unseen aggregation + join/group query; explain edge cases, indexes and complexity.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Expected totals match fixtures, parameterized SQL, independent solution; validate duplicates and null policy.

</details>

---

## Day 152 — LLM/RAG/agent interview

**Understand:** LLM/RAG/agent interviews require clear distinctions and realistic failure handling.

**Trace this example:**

```text
Q: RAG vs fine-tuning? When use workflow vs agent?
```

**Your independent exercise:** Answer 8 questions aloud; design safe tool loop and debug unsupported answer scenario.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

RAG supplies retrieved context, fine-tuning changes model behavior; bounded tool execution and evidence required.

</details>

---

## Day 153 — Full mock interview

**Understand:** Full mock interview integrates behavioral, coding, systems, AI and project defense.

**Trace this example:**

```text
Intro→coding→debug→design→project Q&A→feedback
```

**Your independent exercise:** Run 120-minute mock with mentor, track independence and feedback; revise weakest two areas.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Score based on observed answers/tests, not confidence. Reschedule gate if mandatory safety/coding gaps remain.

</details>

---

## Day 154 — Job search and tailored application

**Understand:** Targeted applications match evidence to role requirements rather than mass keyword stuffing.

**Trace this example:**

```text
JD requirements→skills evidence matrix→tailored resume→application log
```

**Your independent exercise:** Select 3 actual suitable job descriptions, map requirements to verified work and identify gaps.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Tailor truthful resume, track company/role/date/status; no private data or fake claims.

</details>

---

## Day 155 — Final capstone defense

**Understand:** Final defense proves ownership: explain architecture, reproduce demo and implement a change independently.

**Trace this example:**

```text
Prompt: what fails if dependency returns 429? Show trace and fix.
```

**Your independent exercise:** Present capstone to mentor, handle unseen failure, add safe feature, explain alternatives and known limitations.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Demo and tests pass, independent reasoning clear, no hidden manual steps. Document unresolved limitations.

</details>

---

## Day 156 — Day 156 final milestone

**Understand:** Final milestone measures readiness against evidence, not days elapsed. Continue remediation if gates are unmet.

**Trace this example:**

```text
Review assessments, projects, independent solutions, interviews and application plan.
```

**Your independent exercise:** Complete final readiness audit, verify required project/safety gates and draft next 30-day improvement plan.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Pass only if rubric and evidence meet requirements; no guarantee of employment. Preserve revision history.

</details>

---

