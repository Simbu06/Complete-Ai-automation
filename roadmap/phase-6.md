# Phase 6 — Production engineering, portfolio & job preparation

Future daily detail is a proposed expansion of the recovered original sequence, not a transcript. Six core days per week, 120 minutes each; seventh day flexible recovery/rest. Daily allocation: 25m concepts + 30m guided implementation + 45m independent practice + 20m tests/explanation/notes. Assessment days: 15m read + 65m closed-book implementation + 25m tests + 15m explanation unless a mock specifies its own 120m allocation. Stop if gate not met; see [assessment policy](../assessments/README.md).

## Week 21: Async programming

Prerequisite: Phase 5 passed. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 121 — Sync vs async

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Explain I/O-bound vs CPU-bound work, event loop, coroutine, await; compare sequential and concurrent mock requests.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 121: Sync vs async, prerequisite Phase 5 passed. Start with a diagnostic and simple example, then guide this task: Explain I/O-bound vs CPU-bound work, event loop, coroutine, await; compare sequential and concurrent mock requests. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 122 — asyncio tasks

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Use gather or TaskGroup where supported, cancellation and exception semantics; demonstrate timeout.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 122: asyncio tasks, prerequisite Day 121. Start with a diagnostic and simple example, then guide this task: Use gather or TaskGroup where supported, cancellation and exception semantics; demonstrate timeout. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 123 — Async HTTP

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Use async client with shared session, explicit timeouts and safe closing; mock network calls.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 123: Async HTTP, prerequisite Day 122. Start with a diagnostic and simple example, then guide this task: Use async client with shared session, explicit timeouts and safe closing; mock network calls. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 124 — Concurrency control

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Bound concurrency with semaphore, handle rate limit and backpressure; distinguish concurrency from throughput.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 124: Concurrency control, prerequisite Day 123. Start with a diagnostic and simple example, then guide this task: Bound concurrency with semaphore, handle rate limit and backpressure; distinguish concurrency from throughput. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 125 — Async monitoring exercise

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Fetch synthetic server states concurrently, return successes plus per-server failures, measure timing with mock delay.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 125: Async monitoring exercise, prerequisite Day 124. Start with a diagnostic and simple example, then guide this task: Fetch synthetic server states concurrently, return successes plus per-server failures, measure timing with mock delay. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 126 — Week 21 assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Implement bounded async collector; test timeout, exception, cancellation and no lost results; explain CPU-bound limitation.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 126: Week 21 assessment, prerequisite Day 125. Start with a diagnostic and simple example, then guide this task: Implement bounded async collector; test timeout, exception, cancellation and no lost results; explain CPU-bound limitation. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 21 assessment answer / expected evidence (open after attempt)</summary>

Expected: concurrency never above limit, failed request isolated according to policy, resources closed, timeouts bounded, stable aggregation and deterministic tests.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What is await?** Suspend coroutine until awaitable resolves, allowing other tasks to progress.
2. **When not use asyncio?** CPU-heavy blocking work needs process/thread or separate worker depending workload; don't block loop.
3. **How avoid overload?** Bound concurrency, queue size, deadlines and retry budgets; measure rate and backpressure.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 22: Deployment and monitoring

Prerequisite: Week 21 gate. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 127 — Container packaging

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Build reproducible image with pinned tested dependencies, non-root user where practical, .dockerignore and health check.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 127: Container packaging, prerequisite Week 21 gate. Start with a diagnostic and simple example, then guide this task: Build reproducible image with pinned tested dependencies, non-root user where practical, .dockerignore and health check. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 128 — Configuration and CI

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Set env per environment, GitHub Actions lint/test/build, no secrets in artifacts; review failed build.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 128: Configuration and CI, prerequisite Day 127. Start with a diagnostic and simple example, then guide this task: Set env per environment, GitHub Actions lint/test/build, no secrets in artifacts; review failed build. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 129 — Production deployment basics

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Deploy to local Docker or chosen cloud sandbox; TLS/auth for exposed endpoint, managed secrets, least privilege.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 129: Production deployment basics, prerequisite Day 128. Start with a diagnostic and simple example, then guide this task: Deploy to local Docker or chosen cloud sandbox; TLS/auth for exposed endpoint, managed secrets, least privilege. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 130 — Observability

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Structured logs, correlation IDs, metrics for errors/latency/queue depth/token cost, health vs readiness; simulate alert.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 130: Observability, prerequisite Day 129. Start with a diagnostic and simple example, then guide this task: Structured logs, correlation IDs, metrics for errors/latency/queue depth/token cost, health vs readiness; simulate alert. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 131 — Reliability and rollback

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Backup/restore test data, version image, define rollback, run incident playbook and simulate dependency failure.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 131: Reliability and rollback, prerequisite Day 130. Start with a diagnostic and simple example, then guide this task: Backup/restore test data, version image, define rollback, run incident playbook and simulate dependency failure. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 132 — Week 22 assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Run CI and deploy sample app, show health check/logs/metrics and rollback; explain security and secret boundaries.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 132: Week 22 assessment, prerequisite Day 131. Start with a diagnostic and simple example, then guide this task: Run CI and deploy sample app, show health check/logs/metrics and rollback; explain security and secret boundaries. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 22 assessment answer / expected evidence (open after attempt)</summary>

Expected: reproducible setup, tests before deployment, no committed key, health and readiness distinguish failures, restore/rollback demonstrated locally or cloud sandbox.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What is CI/CD?** Automated integration checks and controlled release pipeline; deployment policy may require approval.
2. **Readiness vs liveness?** Ready to accept traffic vs process still alive; checks have different roles.
3. **How debug production latency?** Correlate request traces, dependency timings, queue depth and resource metrics; reproduce and roll back if needed.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 23: AI Operations Engineer Agent capstone

Prerequisite: Weeks 17–22 gates. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 133 — Capstone requirements

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Define synthetic queue incident types, acceptance criteria, data contract, threat model and architecture for P5.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 133: Capstone requirements, prerequisite Weeks 17–22 gates. Start with a diagnostic and simple example, then guide this task: Define synthetic queue incident types, acceptance criteria, data contract, threat model and architecture for P5. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 134 — Collectors and retrieval

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Connect P1/P2 synthetic data sources and P4 runbook retriever; validate evidence and permissions, use mocks.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 134: Collectors and retrieval, prerequisite Day 133. Start with a diagnostic and simple example, then guide this task: Connect P1/P2 synthetic data sources and P4 runbook retriever; validate evidence and permissions, use mocks. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 135 — Agent graph

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Implement classify -> diagnostics -> runbook -> plan -> approval -> mock action -> verify with bounded state and audit.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 135: Agent graph, prerequisite Day 134. Start with a diagnostic and simple example, then guide this task: Implement classify -> diagnostics -> runbook -> plan -> approval -> mock action -> verify with bounded state and audit. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 136 — Integration and safety tests

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Inject 429, 202 pending, 500, duplicates, missing runbook, tool timeout, malicious data, rejected approval and crash/replay.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 136: Integration and safety tests, prerequisite Day 135. Start with a diagnostic and simple example, then guide this task: Inject 429, 202 pending, 500, duplicates, missing runbook, tool timeout, malicious data, rejected approval and crash/replay. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 137 — Capstone deployment/demo

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Docker compose, CI, seed data, README, diagram, eval results, cost/latency, audit log and rollback/runbook.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 137: Capstone deployment/demo, prerequisite Day 136. Start with a diagnostic and simple example, then guide this task: Docker compose, CI, seed data, README, diagram, eval results, cost/latency, audit log and rollback/runbook. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 138 — Capstone milestone

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Demo independently, explain architecture and tradeoffs; implement a small feature under time limit and pass mandatory tests.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 138: Capstone milestone, prerequisite Day 137. Start with a diagnostic and simple example, then guide this task: Demo independently, explain architecture and tradeoffs; implement a small feature under time limit and pass mandatory tests. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 23 assessment answer / expected evidence (open after attempt)</summary>

Expected: all P5 mandatory safety tests pass, no live production access, diagnosis evidence cited, side effect simulated and approval required, replay safe, reproducible demo and limitations.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What should an ops agent automate?** Bounded diagnosis/recommendation first; risky actions require separate authorization and verification.
2. **How distinguish 202 from failure?** Domain contract says accepted/pending; track status until terminal result within deadline.
3. **How prove agent reliability?** Deterministic unit/integration tests, held-out scenarios, adversarial cases, observed trace and human-reviewed outcomes.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 24: Portfolio and cloud deployment

Prerequisite: Capstone milestone passed. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 139 — Portfolio inventory

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Audit P1–P5 repos: README, setup, architecture, test results, safe data, meaningful commits; remove credentials.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 139: Portfolio inventory, prerequisite Capstone milestone passed. Start with a diagnostic and simple example, then guide this task: Audit P1–P5 repos: README, setup, architecture, test results, safe data, meaningful commits; remove credentials. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 140 — Cloud basics

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Compare VM/container service/managed database, IAM, network, costs and environment variables; choose budget-limited sandbox.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 140: Cloud basics, prerequisite Day 139. Start with a diagnostic and simple example, then guide this task: Compare VM/container service/managed database, IAM, network, costs and environment variables; choose budget-limited sandbox. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 141 — Deploy portfolio demo

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Deploy one safe read-only demo or document local alternative, use secrets, HTTPS and spending limits; tear down unused services.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 141: Deploy portfolio demo, prerequisite Day 140. Start with a diagnostic and simple example, then guide this task: Deploy one safe read-only demo or document local alternative, use secrets, HTTPS and spending limits; tear down unused services. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 142 — Demo and documentation

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Create 2–3 minute demo script, screenshots, sample inputs/outputs, limitations and reproducible commands.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 142: Demo and documentation, prerequisite Day 141. Start with a diagnostic and simple example, then guide this task: Create 2–3 minute demo script, screenshots, sample inputs/outputs, limitations and reproducible commands. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 143 — Independent portfolio enhancement

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Add useful capstone feature without AI code, benchmark and write technical decision record.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 143: Independent portfolio enhancement, prerequisite Day 142. Start with a diagnostic and simple example, then guide this task: Add useful capstone feature without AI code, benchmark and write technical decision record. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 144 — Week 24 assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Fresh clone verification, demo walkthrough, explain deployment/IAM/rollback and report actual evidence.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 144: Week 24 assessment, prerequisite Day 143. Start with a diagnostic and simple example, then guide this task: Fresh clone verification, demo walkthrough, explain deployment/IAM/rollback and report actual evidence. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 24 assessment answer / expected evidence (open after attempt)</summary>

Expected: fresh clone runnable, no secrets, real test output, safe demo accessible locally or cloud, documented cost/cleanup, truthful portfolio claims.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What is IAM?** Identity and access management; grants narrowly scoped permissions to actors.
2. **Why pin dependencies?** Reproducibility and controlled upgrades; still scan and update vulnerabilities.
3. **How demonstrate impact without real company data?** Synthetic benchmarks, measured reliability and honest limitations, no invented production metrics.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 25: System design, interviews, resume and LinkedIn

Prerequisite: Week 24 gate. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 145 — System design fundamentals

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Draw service/data/workflow boundaries, requirements, scale estimates, failure modes, security and tradeoffs.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 145: System design fundamentals, prerequisite Week 24 gate. Start with a diagnostic and simple example, then guide this task: Draw service/data/workflow boundaries, requirements, scale estimates, failure modes, security and tradeoffs. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 146 — Automation design interview

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Design durable incident workflow with webhook, queue, DB, idempotency, retries, human approval and observability.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 146: Automation design interview, prerequisite Day 145. Start with a diagnostic and simple example, then guide this task: Design durable incident workflow with webhook, queue, DB, idempotency, retries, human approval and observability. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 147 — AI system design interview

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Design RAG+agent system with eval, latency/cost budget, permission filters, hallucination safeguards and fallback.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 147: AI system design interview, prerequisite Day 146. Start with a diagnostic and simple example, then guide this task: Design RAG+agent system with eval, latency/cost budget, permission filters, hallucination safeguards and fallback. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 148 — Resume writing

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Draft truthful one-page resume: transferable process experience, projects, measured demo metrics, skills matched to target roles.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 148: Resume writing, prerequisite Day 147. Start with a diagnostic and simple example, then guide this task: Draft truthful one-page resume: transferable process experience, projects, measured demo metrics, skills matched to target roles. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 149 — LinkedIn and project storytelling

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Write headline/about and STAR stories; explain project problem, architecture, decisions, tests and limitations in 2 minutes.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 149: LinkedIn and project storytelling, prerequisite Day 148. Start with a diagnostic and simple example, then guide this task: Write headline/about and STAR stories; explain project problem, architecture, decisions, tests and limitations in 2 minutes. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 150 — Week 25 mock assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: 45m coding + 30m system design + 20m project explanation + 25m feedback/revision; score with mock rubric.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 150: Week 25 mock assessment, prerequisite Day 149. Start with a diagnostic and simple example, then guide this task: 45m coding + 30m system design + 20m project explanation + 25m feedback/revision; score with mock rubric. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 25 assessment answer / expected evidence (open after attempt)</summary>

Expected: working tested code, design addresses retries/idempotency/security/metrics, project explanation truthful and concise, resume claims evidence-linked; record gaps.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **How start system design?** Clarify functional/nonfunctional requirements, constraints and failure policy before components.
2. **How answer STAR?** Situation, Task, Action, Result; use truthful evidence and reflect learning.
3. **How choose between rules and LLM?** Rules for predictable decisions, LLM for unstructured interpretation; validate model outputs and constrain effects.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 26: Mock interviews, applications and final readiness

Prerequisite: Week 25 mock and portfolio ready. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 151 — Independent Python/SQL interview

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Timed new grouping problem, SQL joins/grouping/index explanation, API error classification; no AI assistance.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 151: Independent Python/SQL interview, prerequisite Week 25 mock and portfolio ready. Start with a diagnostic and simple example, then guide this task: Timed new grouping problem, SQL joins/grouping/index explanation, API error classification; no AI assistance. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 152 — LLM/RAG/agent interview

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Answer conceptual and scenario questions, debug hallucination/tool error and design evaluation.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 152: LLM/RAG/agent interview, prerequisite Day 151. Start with a diagnostic and simple example, then guide this task: Answer conceptual and scenario questions, debug hallucination/tool error and design evaluation. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 153 — Full mock interview

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Simulate 60m technical interview with coding, troubleshooting and architecture; 60m review and fixes.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 153: Full mock interview, prerequisite Day 152. Start with a diagnostic and simple example, then guide this task: Simulate 60m technical interview with coding, troubleshooting and architecture; 60m review and fixes. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 154 — Job search and tailored application

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Identify relevant AI automation/workflow/backend roles, compare requirements, tailor truthful resume and GitHub links, log applications.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 154: Job search and tailored application, prerequisite Day 153. Start with a diagnostic and simple example, then guide this task: Identify relevant AI automation/workflow/backend roles, compare requirements, tailor truthful resume and GitHub links, log applications. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 155 — Final capstone defense

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Fresh clone, demo tests, architecture walkthrough, security threats and one independent change; create gaps list.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 155: Final capstone defense, prerequisite Day 154. Start with a diagnostic and simple example, then guide this task: Fresh clone, demo tests, architecture walkthrough, security threats and one independent change; create gaps list. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 156 — Day 156 final milestone

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Take final readiness evaluation, score code/design/project/interview, record evidence, decide apply-ready or targeted remediation; write 30-day post-plan practice.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 156: Day 156 final milestone, prerequisite Day 155. Start with a diagnostic and simple example, then guide this task: Take final readiness evaluation, score code/design/project/interview, record evidence, decide apply-ready or targeted remediation; write 30-day post-plan practice. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 26 assessment answer / expected evidence (open after attempt)</summary>

Expected: >=80/100 on final rubric and mandatory safety/independent coding gates; truthful resume, portfolio runnable, application tracker; if below threshold, repeat weak areas and reassess, not automatic graduation.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What makes automation production-ready?** Reliable, tested, observable, recoverable, secure, documented and operable by others.
2. **How handle a question you don't know?** Clarify assumptions, reason aloud, propose test/verification and acknowledge uncertainty.
3. **How present capstone in interview?** Problem, constraints, design, independent contribution, tests/results, limitations and next improvement.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

