# Phase 2 — Backend & traditional automation

Status: future daily detail is a proposed expansion of the recovered original sequence, not a transcript. Day 1 and Day 2 titles and Day 1.1 are historical. Six core days per week, 120 minutes each (312 hours total across all phases). Use buffer day for recovery/rest. The extra historical Day 1.1 is not a numbered core day. Each day's time: 25m concepts + 30m guided implementation + 45m independent practice + 20m tests/explanation/notes. On assessment days: 15m read + 65m closed-book implementation + 25m tests + 15m explanation. Stop if gate not met; see [assessment policy](../assessments/README.md).

## Week 5: REST APIs and authentication

Prerequisite: Phase 1 passed. Use official documentation and synthetic data. Record output in progress tracker.

### Day 025 — HTTP and REST basics

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Inspect method, URL, headers, body and status; build GET request against a local or public test API.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 25: HTTP and REST basics, prerequisite Phase 1 passed. Start with a diagnostic and simple example, then guide this task: Inspect method, URL, headers, body and status; build GET request against a local or public test API. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 026 — Python requests and JSON

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Use timeout, response.status_code, raise_for_status and response.json; parse nested data and handle bad JSON.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 26: Python requests and JSON, prerequisite Day 25. Start with a diagnostic and simple example, then guide this task: Use timeout, response.status_code, raise_for_status and response.json; parse nested data and handle bad JSON. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 027 — Methods and resource semantics

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Practice GET/POST/PUT/PATCH/DELETE on a mock API, distinguish safe and idempotent methods.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 27: Methods and resource semantics, prerequisite Day 26. Start with a diagnostic and simple example, then guide this task: Practice GET/POST/PUT/PATCH/DELETE on a mock API, distinguish safe and idempotent methods. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 028 — Authentication and secrets

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Compare API keys, bearer tokens, Basic and OAuth flow concepts; use .env and redacted logs.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 28: Authentication and secrets, prerequisite Day 27. Start with a diagnostic and simple example, then guide this task: Compare API keys, bearer tokens, Basic and OAuth flow concepts; use .env and redacted logs. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 029 — API integration exercise

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Build a client with base URL, query params, auth header and timeout; mock success, 401, 403 and invalid JSON.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 29: API integration exercise, prerequisite Day 28. Start with a diagnostic and simple example, then guide this task: Build a client with base URL, query params, auth header and timeout; mock success, 401, 403 and invalid JSON. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 030 — Week 5 closed-book assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Implement a testable API client and classify 200, 202, 401, 403, 429 and 500; explain authentication vs authorization.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 30: Week 5 closed-book assessment, prerequisite Day 29. Start with a diagnostic and simple example, then guide this task: Implement a testable API client and classify 200, 202, 401, 403, 429 and 500; explain authentication vs authorization. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 5 assessment answer / expected evidence (open after attempt)</summary>

Expected: 202 pending by contract, 401 unauthenticated, 403 forbidden, 429 rate limit, 500 server failure; timeout and error classification tested; no keys in source.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What is REST?** Architectural style with resources, standard interface and stateless requests.
2. **What is a bearer token?** Credential granted to whoever presents it; protect in transit/storage.
3. **A POST times out: retry?** Outcome is unknown; use idempotency key or verify remote state before replay.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 6: Webhooks, pagination and retries

Prerequisite: Week 5 gate. Use official documentation and synthetic data. Record output in progress tracker.

### Day 031 — Pagination

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Implement cursor and page-number mock iteration; stop on absent next cursor, bound max pages and detect repeated cursor.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 31: Pagination, prerequisite Week 5 gate. Start with a diagnostic and simple example, then guide this task: Implement cursor and page-number mock iteration; stop on absent next cursor, bound max pages and detect repeated cursor. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 032 — Timeouts, backoff and rate limits

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Retry transient GET failures using capped exponential backoff+jitter; honor Retry-After and limit attempts.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 32: Timeouts, backoff and rate limits, prerequisite Day 31. Start with a diagnostic and simple example, then guide this task: Retry transient GET failures using capped exponential backoff+jitter; honor Retry-After and limit attempts. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 033 — Webhook basics

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Compare polling vs event push; parse local event JSON and return timely acknowledgment.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 33: Webhook basics, prerequisite Day 32. Start with a diagnostic and simple example, then guide this task: Compare polling vs event push; parse local event JSON and return timely acknowledgment. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 034 — Webhook integrity and dedupe

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Verify HMAC signature on raw body, timestamp/replay window, unique event ID and idempotent handling.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 34: Webhook integrity and dedupe, prerequisite Day 33. Start with a diagnostic and simple example, then guide this task: Verify HMAC signature on raw body, timestamp/replay window, unique event ID and idempotent handling. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 035 — Resilient integration

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Mock 429 then success, permanent 400, repeated cursor and duplicate webhook; record attempt count and failures.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 35: Resilient integration, prerequisite Day 34. Start with a diagnostic and simple example, then guide this task: Mock 429 then success, permanent 400, repeated cursor and duplicate webhook; record attempt count and failures. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 036 — Week 6 closed-book assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Implement paginated client and webhook dedupe; show retry policy with mock clock and signature failure test.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 36: Week 6 closed-book assessment, prerequisite Day 35. Start with a diagnostic and simple example, then guide this task: Implement paginated client and webhook dedupe; show retry policy with mock clock and signature failure test. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 6 assessment answer / expected evidence (open after attempt)</summary>

Expected: all pages once, repeated cursor stops, 429 follows bounded retry, 400 not retried, invalid signature rejected, event ID uniquely processed.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **Polling vs webhook?** Pull at intervals vs server pushes event; webhooks need accessible reliable receiver.
2. **Why jitter?** Randomizes retry delay to reduce synchronized load spikes.
3. **How handle webhook duplicates?** Store unique event ID atomically with side-effect state; acknowledge repeats safely.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 7: FastAPI and Pydantic

Prerequisite: Week 6 gate. Use official documentation and synthetic data. Record output in progress tracker.

### Day 037 — Backend and FastAPI

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Create local /health and /incidents endpoints; run uvicorn; inspect generated OpenAPI docs.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 37: Backend and FastAPI, prerequisite Week 6 gate. Start with a diagnostic and simple example, then guide this task: Create local /health and /incidents endpoints; run uvicorn; inspect generated OpenAPI docs. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 038 — Pydantic models

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Declare typed incident request/response schema and field constraints; test invalid input returns validation error.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 38: Pydantic models, prerequisite Day 37. Start with a diagnostic and simple example, then guide this task: Declare typed incident request/response schema and field constraints; test invalid input returns validation error. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 039 — Routing and dependency injection

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Split routers/service/repository and inject fake storage; manage status codes and error responses.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 39: Routing and dependency injection, prerequisite Day 38. Start with a diagnostic and simple example, then guide this task: Split routers/service/repository and inject fake storage; manage status codes and error responses. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 040 — API testing

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Use TestClient with test DB or fake dependency; test 201, 404, validation failure and duplicate event.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 40: API testing, prerequisite Day 39. Start with a diagnostic and simple example, then guide this task: Use TestClient with test DB or fake dependency; test 201, 404, validation failure and duplicate event. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 041 — API security and configuration

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Add authentication dependency for protected mutation, input limits, safe errors, settings and CORS basics.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 41: API security and configuration, prerequisite Day 40. Start with a diagnostic and simple example, then guide this task: Add authentication dependency for protected mutation, input limits, safe errors, settings and CORS basics. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 042 — Week 7 closed-book assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Create POST/GET incident API with validation and fake repository; test valid, invalid, unauthorized and absent records.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 42: Week 7 closed-book assessment, prerequisite Day 41. Start with a diagnostic and simple example, then guide this task: Create POST/GET incident API with validation and fake repository; test valid, invalid, unauthorized and absent records. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 7 assessment answer / expected evidence (open after attempt)</summary>

Expected: valid create 201, invalid 422 by default, missing 404, unauthorized 401/403 as contract; no side effects for rejected requests.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What does Pydantic do?** Parses and validates input against types/constraints; not authorization.
2. **What is dependency injection?** Pass dependencies from outside, enabling test doubles and separation.
3. **How scale API work?** Return accepted job ID for long tasks; durable worker handles processing; idempotent enqueue and status endpoint.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 8: SQL, MongoDB, indexing, n8n, Docker and incident project

Prerequisite: Weeks 5–7 gates. Use official documentation and synthetic data. Record output in progress tracker.

### Day 043 — SQL and PostgreSQL

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: CREATE table with constraints; SELECT, WHERE, GROUP BY, JOIN, transaction, unique idempotency key; inspect EXPLAIN.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 43: SQL and PostgreSQL, prerequisite Weeks 5–7 gates. Start with a diagnostic and simple example, then guide this task: CREATE table with constraints; SELECT, WHERE, GROUP BY, JOIN, transaction, unique idempotency key; inspect EXPLAIN. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 044 — MongoDB

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Practice find, updateOne/upsert, updateMany with narrow filter, aggregation and compound index on synthetic data; compare relational vs document.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 44: MongoDB, prerequisite Day 43. Start with a diagnostic and simple example, then guide this task: Practice find, updateOne/upsert, updateMany with narrow filter, aggregation and compound index on synthetic data; compare relational vs document. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 045 — n8n workflow basics

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Local trigger -> HTTP Request -> IF -> error/notification nodes; use credentials and inspect execution.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 45: n8n workflow basics, prerequisite Day 44. Start with a diagnostic and simple example, then guide this task: Local trigger -> HTTP Request -> IF -> error/notification nodes; use credentials and inspect execution. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 046 — Docker fundamentals

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Write Dockerfile and compose for API/database; env, volumes, ports, health checks; avoid committing .env.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 46: Docker fundamentals, prerequisite Day 45. Start with a diagnostic and simple example, then guide this task: Write Dockerfile and compose for API/database; env, volumes, ports, health checks; avoid committing .env. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 047 — Integrate incident management P2

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Webhook -> validation -> durable incident -> rules -> mock notification; run tests and local Docker demo.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 47: Integrate incident management P2, prerequisite Day 46. Start with a diagnostic and simple example, then guide this task: Webhook -> validation -> durable incident -> rules -> mock notification; run tests and local Docker demo. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 048 — Phase 2 milestone

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Demo P2, duplicate/retry/failure cases, query/index reasoning, n8n workflow export with secrets removed and README.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 48: Phase 2 milestone, prerequisite Day 47. Start with a diagnostic and simple example, then guide this task: Demo P2, duplicate/retry/failure cases, query/index reasoning, n8n workflow export with secrets removed and README. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 8 assessment answer / expected evidence (open after attempt)</summary>

Expected: unique event produces one incident; duplicate produces no extra alert, database survives restart, SQL query correct, auth rejects unauthorized, docker compose local demo and test evidence.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **When use SQL vs MongoDB?** SQL fits relational constraints/joins; MongoDB fits document-shaped flexible data; choose by access and consistency needs.
2. **How does index help?** Speeds matching/sorting at cost of storage/write overhead; verify execution plan.
3. **What if notification succeeds but database update fails?** Use outbox/idempotency and reconcile uncertain delivery, rather than blind duplicate sends.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

