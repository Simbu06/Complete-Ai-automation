# Interview preparation and job transition

Target: AI Automation Engineer / AI Workflow Engineer / Python Automation Engineer / relevant junior backend or GenAI integration roles. Six-month target around June 2027, above INR 4 LPA aspirational, not guaranteed. Initial profile: Process Associate with about 1 year 4 months IT experience in Dec 2026; practical automation exposure and developing independent coding. Do not claim employment experience in AI that has not happened.

## Study bank by phase

Each week includes beginner/intermediate/advanced questions with answers inside the phase documents. There are 78 such question-answer pairs across 26 weeks, plus historical notes and the cross-topic scenarios below. Attempt answers aloud before reading. Practice 10–15 minutes during regular revision, and dedicated mock interviews in Weeks 25–26.

| Topics | Question bank |
| --- | --- |
| Python, DSA, OOP, Git, logging, testing | [Phase 1](../roadmap/phase-1.md), [Day 1](../notes/day-01-python-for-automation.md), [Day 1.1](../notes/day-01-1-python-revision.md) |
| HTTP, REST, auth, FastAPI, SQL, MongoDB, n8n, Docker | [Phase 2](../roadmap/phase-2.md) |
| LLMs, prompts, structured outputs, tool calls, costs | [Phase 3](../roadmap/phase-3.md) |
| Embeddings, vectors, chunking, pgvector, RAG | [Phase 4](../roadmap/phase-4.md) |
| LangGraph, state, MCP, tool safety | [Phase 5](../roadmap/phase-5.md) |
| Async, CI, cloud, design, portfolio | [Phase 6](../roadmap/phase-6.md) |

## Cross-topic interview questions and model answers

**Beginner:** List vs tuple vs set vs dict? List ordered mutable sequence, tuple fixed slots (hashable only when members hashable), set unique hashable elements without guaranteed iteration order, dict maps unique hashable keys to values in insertion order. Choose by data contract and operations.

**Beginner:** What is a Python module/package? Module is importable code unit; package groups modules. Split I/O, business logic, configuration and entry point; avoid side effects at import.

**Beginner:** Git commit vs push? Commit records changes locally; push transfers commits to a remote branch. Never commit secrets; rotate if exposed.

**Intermediate:** GET vs POST vs PATCH? GET reads; POST often creates/submits; PATCH partially changes resource. Idempotency depends on contract; GET is safe/idempotent by HTTP semantics; POST not inherently idempotent.

**Intermediate:** How handle 202, 429, 500? 202 means accepted, not necessarily completed; poll status or await callback with deadline. 429 honor Retry-After and retry budget. 500 may be transient; retry only safe/idempotent operations, monitor persistent error.

**Intermediate:** SQL joins vs grouping? JOIN combines related rows; GROUP BY aggregates groups. Check one-to-many multiplicity to avoid double counting. Use unique event ID for dedupe. Index chosen based on query pattern.

**Intermediate:** MongoDB updateMany safeguards? Match narrow, explicit filter, count/dry-run on synthetic/test data, review before write, validate backup/rollback, inspect matched/modified counts; don't confuse no-op with no match. Do not use actual employer database in interview demo.

**Intermediate:** Why Docker? Reproducible dependencies and runtime isolation; not equivalent to VM or security guarantee. Image template vs running container, volume for persistence, port exposure controlled.

**Intermediate:** n8n vs Python? n8n good for quick integration/orchestration and visual debugging; Python for custom complex logic and testability. Hybrid with API interface, credentials stored securely.

**Intermediate:** Prompt vs fine-tune vs RAG? Prompt instructs with current context; fine-tune changes learned behavior; RAG retrieves external knowledge dynamically. Choose by need, cost and evaluation.

**Intermediate:** Why schema validation? Prevent invalid output from entering downstream workflow, but schema cannot prove truth or authorization. Check semantics and permissions separately.

**Advanced:** System receives duplicate webhooks while worker crashes. Design? Verify auth, store event unique constraint atomically with durable work/outbox, worker leases and idempotency key, bounded retry, dead-letter/review, reconcile uncertain side effects, observe correlation IDs.

**Advanced:** RAG gives outdated answer. Debug? Check document versions, ingestion hashes, stale chunks, embedding compatibility, retrieval ranks, access filters, prompt context and generated citation. Reindex as needed and add regression case.

**Advanced:** Agent proposes expensive unsafe action based on malicious document. Design? Treat content as untrusted, allowlist typed tools, enforce least privilege, validate exact arguments, dry-run, human approval bound to action/version, time/token/step limits, audit and verify outcome. Deny if no authorization.

**Advanced:** How measure an AI automation pipeline? Use fixed eval dataset and deterministic unit tests; report task accuracy, retrieval recall, citation support, format validity, abstention, safety failures, latency percentiles, token/cost and escalation. Compare baseline and candidate under same conditions.

**Advanced:** A service is slow after deployment. Debug? Check resource saturation, error and latency metrics, request traces, dependency timings and queue backlog. Compare release versions, roll back if impact warrants, reproduce and add regression.

## Mock interview formats

- Weekly: answer three phase questions and one practical variant; score clarity and correctness.
- Week 25 mock: 45m coding, 30m design, 20m project explanation, 25m feedback.
- Week 26: 60m technical mock (20m Python/SQL, 15m APIs/debug, 15m AI/RAG/agent scenario, 10m project defense) + 60m corrections and new exercise.
- Behavioral: tell me about yourself, automation improvement, difficult bug, learning new tool, communicating incidents, mistake and recovery, prioritizing tasks. Use Situation/Task/Action/Result; don't fabricate figures.

Mock score out of 100: coding 30, technical accuracy 25, design 20, project evidence 15, communication 10. Pass proposed >=80; revise weak categories and retake new variant.

## Resume and portfolio

One-page resume structure: contact and GitHub/LinkedIn links; 2–3 line summary; experience with truthful duties and automation improvements; skills grouped by language/backend/data/AI/DevOps; 2–3 strongest projects with actual measured evidence; education. Example bullet template: "Built a synthetic incident triage service using FastAPI and PostgreSQL; implemented [real feature], verified [actual test count/results], documented [failure recovery]." Replace brackets with evidence; never claim unmeasured time savings or real production usage.

GitHub profile: pin P2/P3/P4/P5 or combined capstone; clean README with problem, architecture, stack, setup, demo, tests/eval, decisions, known limitations; no credentials/employer data. Use meaningful commit history, original code, reproducible local demo. Prepare 2-minute project pitch: problem 20s, design 35s, own contribution 25s, tests/metrics 25s, limitation/next step 15s. Prepare 5-minute architecture deep dive and one failure postmortem. 

LinkedIn: headline based on actual role and developing skills (e.g. Process Associate | Python Automation | Building AI Workflows); project posts with sanitized screenshots and learning outcomes. Track application role, company, link, date, requirements/gaps, resume version, stage, follow-up and interview feedback. Tailor by requirements, don't spam. Research current roles/pay only when applying.

## Interview AI prompts

"Interview me for a junior AI Automation Engineer role based on [phase/topic]. Ask one question at a time, beginning with fundamentals then scenario and coding. Wait for my answer; do not lead or reveal it. After each answer grade correctness, clarity and depth, explain gaps, and give a follow-up. End with a score and revision plan."

"Give me a 45-minute independent coding challenge aligned to Python/API/SQL automation. Provide constraints and examples, not solutions. Review code and test cases after I submit. Ask time/space complexity and an edge case."

"Run a system design interview: design an AI incident automation workflow with durable state, RAG, tools, human approval, observability and budget. Let me clarify requirements, sketch architecture and tradeoffs. Challenge retries, duplicate events, crash/replay, tenant boundaries and deployment. Score using evidence."

"Review my actual resume and GitHub project evidence against this job description [paste]. Identify gaps and rewrite bullets truthfully; do not invent achievements or inflate my experience. Suggest a focused study plan and mock questions."
