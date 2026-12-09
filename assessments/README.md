# Assessments, scoring and mastery gates

This assessment system is a proposed operationalization of the original assessment-driven roadmap. Historical Day 1 (65/100) and Day 1.1 (97/100, quiz 6/6) remain unchanged. No future score is pre-filled.

## Weekly assessment process

Each of the 26 weekly tests is at the sixth core day of its week, in the relevant phase file. Use 120 minutes: 15m read/design, 65m independent code, 25m tests, 15m explanation; mock interviews specify a different split. Use docs for syntax only if permitted; no AI-generated code during scored independent work. Mentor should record assistance and distinguish assisted from independent. Open the expected evidence only after attempting. For Week 1–4 see [phase 1](../roadmap/phase-1.md); W5–8 [phase 2](../roadmap/phase-2.md); W9–12 [phase 3](../roadmap/phase-3.md); W13–16 [phase 4](../roadmap/phase-4.md); W17–20 [phase 5](../roadmap/phase-5.md); W21–26 [phase 6](../roadmap/phase-6.md).

| Criterion | Points | Evidence |
| --- | ---: | --- |
| Correctness and requirements | 35 | Expected outputs and actual run |
| Independent problem solving | 20 | Learner writes and explains solution without generated code |
| Tests and edge cases | 20 | Normal, empty, invalid, failure and regression cases as applicable |
| Conceptual explanation | 15 | Why, tradeoffs, complexity or architecture |
| Code quality and operational hygiene | 10 | Readable, modular, safe logs/config/docs |
| Total | 100 | Score each criterion and justify |

Suggested pass >=80/100 AND independent >=14/20 AND required correctness/security tests pass. 65–79 or independent below threshold: targeted revision + new variant; below 65: reteach and practice simpler exercises first. Do not use averages to hide a safety failure. Do not change historical marks. An AI mentor that cannot run tests must mark results unverified and request local test output; no fabricated pass.

## Milestones and readiness

| Gate | Core day | Required evidence |
| --- | ---: | --- |
| Phase 1 | 24 | P1 runnable, aggregation correct, own new metric, tests, explanation of functions/OOP/Git/logging |
| Phase 2 | 48 | P2 API/schema/auth, database persistence, retry/dedupe, n8n and local Docker, independent endpoint change |
| Phase 3 | 72 | P3 structured outputs, safe tool execution, held-out evaluation, cost bound, draft-only human review |
| Phase 4 | 96 | P4 retrieval and answer eval, source citations, ACL, reindex, abstention, independent retrieval change |
| Phase 5 | 120 | bounded graph, read-only MCP, tool validation, state/checkpoint, approval and replay tests |
| Capstone | 138 | P5 mandatory tests, fresh clone demo, timed feature, architecture and safety defense |
| Final phase 6 | 156 | final rubric below, P1–P5 documented, capstone runnable, interview and resume evidence |

For phases 1–5 and capstone use weekly rubric plus mandatory project tests from [project handbook](../projects/README.md). For Phase 5, use simulated approval exercise and its mandatory cases; capstone integration occurs later. For final phase use final rubric. Reassess with a different task. A missed calendar day does not advance the learning day.

## Practical assessment bank (supplementary; hide answers until submission)

### A — Python aggregation (beginner)
Given [{"server":"A","queueid":1,"count":3},{"server":"B","queueid":1,"count":5},{"server":"A","queueid":1,"count":4}], return total and occurrences keyed by server and queue. Explain why an outer metric lookup is wrong. Test empty input and negative count.

<details><summary>Answer</summary>

A/1 -> total 7, occurrences 2; B/1 -> total 5, occurrences 1. Use tuple key, initialize group to zero then increment, reject invalid count explicitly. O(n) expected, O(k) space. The outer dictionary contains group keys, not "total". A valid solution:

```python
def aggregate(rows):
    result = {}
    for row in rows:
        key = (row["server"], row["queueid"])
        count = row["count"]
        if type(count) is not int or count < 0:
            raise ValueError("count must be a nonnegative integer")
        group = result.setdefault(key, {"total": 0, "occurrences": 0})
        group["total"] += count
        group["occurrences"] += 1
    return result
```

</details>

### B — HTTP resilience (intermediate)
Mock GET responses 429 with Retry-After 2 seconds, then 200. A different request returns 400. Explain POST timeout. Implement bounded retries without sleeping real time in tests.
<details><summary>Answer</summary>

Inject clock/sleep and transport. 429 retry after permitted delay with cap/deadline; 400 permanent, stop; 200 parse/validate. A POST timeout is ambiguous: verify remote state or use idempotency key before replay. Test max attempts and elapsed budget.

</details>

### C — SQL and persistence (intermediate)
Given incidents(id,event_id,server,status) with A/500 twice and B/429 once, write counts by server and status; prevent duplicate event IDs.
<details><summary>Answer</summary>

```sql
SELECT server, status, COUNT(*) AS total
FROM incidents
GROUP BY server, status;
```
Add UNIQUE(event_id) with NOT NULL and transaction/upsert policy. Output A/500=2, B/429=1 assuming distinct events. An index on (server,status) may help selective queries; verify EXPLAIN rather than assume.

</details>

### D — LLM schema and cost (intermediate)
Input 1000 tokens at 2 currency units/million; output 500 tokens at 8 units/million. Model returns unsupported category. What happens?
<details><summary>Answer</summary>

Cost = 1000*2/1e6 + 500*8/1e6 = 0.006 units. These are fictional rates. Validate enum, reject unsupported output, bounded retry or review. Never execute invalid output.

</details>

### E — RAG evaluation (advanced)
Relevant documents {A,B,C}, top-3 returned {A,D,B}. Compute precision and recall. The generated answer cites C although it was not retrieved.
<details><summary>Answer</summary>

Precision@3=2/3; recall@3=2/3. Citation C cannot be accepted from that context; reject or abstain, investigate generation separately. Evaluate ACL and source support, not merely citation string presence.

</details>

### F — Agent approval (advanced)
Agent proposes mock retry queue 7; human approves, model then changes target to queue 8. Later process crashes after simulated execution before acknowledgment. Design safe behavior.
<details><summary>Answer</summary>

Bind approval to hash of validated arguments + identity + version + expiry; queue 8 requires new approval. Persist stable action ID and uncertain state; verify actual mock side effect before retry. Deny unauthorized roles, enforce tool allowlist outside model, log decision and outcome, test replay.

</details>

### G — Async and production design (advanced)
100 endpoints, max concurrency 5, one hangs and another returns 429. Design collector and monitoring.
<details><summary>Answer</summary>

Use bounded concurrency, explicit per-request/overall deadlines, shared async client, isolate errors by endpoint, retry only allowed transient failures with backoff/jitter, return partial results explicitly. Test maximum simultaneous requests and cancellation; log correlation IDs and metrics; alert on latency/failed counts.

</details>

## Final readiness rubric (Day 156)

| Criterion | Points |
| --- | ---: |
| Independent Python/SQL/API coding and tests | 30 |
| LLM, RAG and agent conceptual/practical troubleshooting | 20 |
| System design, reliability, security and deployment | 20 |
| Capstone defense, runnable portfolio and measured evidence | 20 |
| Communication, resume and interview clarity | 10 |
| Total | 100 |

Ready to apply when >=80/100, independent coding >=22/30, P5 mandatory safety tests passed, reproducible portfolio and truthful resume. This is not a hiring guarantee. A learner may apply earlier while continuing remediation; never misrepresent skills. If a mandatory gate fails, create a focused revision plan with a fresh problem, evidence and reassessment date. 

## Assessment prompt

"Use the assessment for my current week/phase in this repository. Give me the task and test contract, not the answers. Ask me to submit code, test output and reasoning. Review correctness, independence, tests, explanations and hygiene using the rubric; identify errors precisely and explain after my attempt. Record original score, assisted work, unmet gates and revision variant. If I pass, name next learning day; otherwise hold progression. Do not invent test execution or score."

## Revision prompt

"I failed or struggled with [concept]. My mistake was [description]. Give a short conceptual explanation and dry run, one easier exercise, then a different independent assessment with new fixtures. Do not reveal solution before attempt. Ask me to explain root cause and add a regression test. Revisit after 1, 3, 7 days; log reassessment without replacing old score."
