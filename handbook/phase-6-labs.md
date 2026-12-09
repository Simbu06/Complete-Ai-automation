# Phase 6 | Concept lab handbook

[Home](../README.md) · [Day-by-day plan](../roadmap/phase-6.md) · [Assessments](../assessments/README.md)

Use alongside the daily plan. These new worked concept labs are supplementary teaching material, not a recovered historical lesson transcript. Run only synthetic/local examples; install dependencies when needed, verify versions, and never use production credentials. Attempt the lab before opening the answer. SQL and conceptual examples are marked by their syntax; examples with external dependencies need a local test environment.

## Week 21 — Async concurrency and deadlines

### Understand before coding

asyncio lets I/O-bound tasks yield control. Concurrency is not unlimited throughput; protect dependencies with semaphores, timeouts and cancellation.

### Guided example

```python
import asyncio
async def main():
    sem=asyncio.Semaphore(2)
    async def work(x):
        async with sem:
            await asyncio.sleep(0.01)
            return x*x
    return await asyncio.gather(*(work(x) for x in range(4)))
assert asyncio.run(main()) == [0,1,4,9]
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Mock 10 endpoints with 2 concurrent maximum, one timeout and one rate limit; capture partial results.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

Peak concurrency <=2, all results or explicit errors, no hanging task or unclosed session.

</details>

### Debugging traps

Blocking sleep/network calls freeze event loop. Use async client and bounded retries.

### Tutor prompt

> Teach Week 21 concept lab: Async concurrency and deadlines. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 6 daily plan](../roadmap/phase-6.md)

---

## Week 22 — Deployment and observability

### Understand before coding

A container image is immutable release input. Config and secrets belong outside the image. Health checks differ from readiness. Logs, metrics and traces explain failure.

### Guided example

```dockerfile
# Example local Dockerfile; pin versions in real project
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "main.py"]
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Package a synthetic service, run unit tests in CI, simulate DB failure and rollback to previous image.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

Reproducible local build, health/readiness distinguish failure, rollback evidenced. Keep .env out of build context.

</details>

### Debugging traps

Docker does not guarantee security; use non-root and restricted permissions where practical.

### Tutor prompt

> Teach Week 22 concept lab: Deployment and observability. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 6 daily plan](../roadmap/phase-6.md)

---

## Week 23 — Capstone integration and threat model

### Understand before coding

A production-style workflow separates intake, diagnosis, retrieval, proposal, approval, mock action, verification and audit. Every boundary needs validation and recovery.

### Guided example

```text
Event e1 -> run r1 -> read-only diagnosis -> runbook -> proposed action a1
approval(a1, exact args, expiry) -> mock execution -> verify -> audit
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Build P5 integration tests for 429, pending 202, duplicate, no runbook, injection, rejected approval, crash/replay.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

All mandatory safety cases pass; diagnosis cites evidence; no live side effects; reproducible demo and measured latency/cost.

</details>

### Debugging traps

Do not equate LLM plan with authorized command. Design uncertainty and audit before adding autonomy.

### Tutor prompt

> Teach Week 23 concept lab: Capstone integration and threat model. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 6 daily plan](../roadmap/phase-6.md)

---

## Week 24 — Portfolio and cloud operations

### Understand before coding

A portfolio demonstrates independent work and reproducibility. Cloud deployment adds IAM, networking, secrets, ongoing cost and cleanup. A local reproducible demo is valid.

### Guided example

```text
git clone <your-project-url>
cd <project>
python -m venv .venv
# Activate venv, install tested dependencies, run tests and demo per README.
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Ask another person or clean environment to clone project; run documented setup, tests and demo. Prepare cost/cleanup and rollback notes.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

Reproducible test output and demo, no credentials; honest limitations. Optional cloud use only within budget.

</details>

### Debugging traps

Don't claim production usage or metrics you didn't measure; screenshots must be sanitized.

### Tutor prompt

> Teach Week 24 concept lab: Portfolio and cloud operations. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 6 daily plan](../roadmap/phase-6.md)

---

## Week 25 — System design and storytelling

### Understand before coding

Start with requirements, throughput and constraints. Design for failure and authorization. Explain choices, alternatives and measured evidence in a clear narrative.

### Guided example

```text
Scenario: 500 incidents/hour, repeated webhook deliveries, 5 concurrent model calls.
Design: intake -> unique event storage -> bounded worker -> review -> report.
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Sketch architecture and failure paths. Give 2-minute P5 explanation and truthful resume bullet tied to test results.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

Discuss idempotency, queue backpressure, cost limits, observability, human approval and recovery. State assumptions explicitly.

</details>

### Debugging traps

Avoid buzzwords without explaining why. Never invent employer impact or experience.

### Tutor prompt

> Teach Week 25 concept lab: System design and storytelling. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 6 daily plan](../roadmap/phase-6.md)

---

## Week 26 — Readiness and mock interview

### Understand before coding

Job readiness means repeatable independent skills, not calendar completion. Mock interviews expose weak areas. Keep applications evidence-based and learn from feedback.

### Guided example

```text
Mock: 20m Python/SQL, 15m API/debug, 15m AI/RAG/agent design, 10m project defense; then 60m corrections.
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Complete new timed coding task, final capstone defense, resume review and readiness rubric. Plan 30-day gap repair.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

At least 80/100 proposed readiness, independent >=22/30 and all mandatory safety tests. Apply honestly; no hiring guarantee.

</details>

### Debugging traps

A successful demo is not proof of operational reliability. Show tests, tradeoffs and known gaps.

### Tutor prompt

> Teach Week 26 concept lab: Readiness and mock interview. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 6 daily plan](../roadmap/phase-6.md)

---

