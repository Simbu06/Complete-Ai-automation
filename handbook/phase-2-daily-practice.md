# Phase 2 — Day-by-day guided practice

[Home](../README.md) · [Roadmap](../roadmap/phase-2.md) · [Concept labs](phase-2-labs.md)

Each daily card adds a mental model, example, exercise and self-check. Newly authored study notes, not completed sessions. Examples with omitted setup are illustrative; use local fixtures and mocks. Attempt before revealing answers.

## Day 025 — HTTP and REST basics

**Understand:** HTTP requests consist of method, URL, headers and optional body; responses have status, headers and body.

**Trace this example:**

```text
GET /incidents/42 → 200 + JSON; absent ID → 404.
```

**Your independent exercise:** Design request/response for retrieving an incident and classify 200, 202, 400, 401, 403, 404, 429, 500.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

202 accepted, 429 rate limited, 401 authentication, 403 authorization. Distinguish client and server errors.

</details>

---

## Day 026 — Python requests and JSON

**Understand:** Requests needs timeouts and response validation; JSON decoding is separate from HTTP success.

**Trace this example:**

```text
r=requests.get(url,timeout=(3,10)); r.raise_for_status(); data=r.json()
```

**Your independent exercise:** Use a mocked endpoint with valid JSON, invalid JSON and timeout. Extract nested incident IDs.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Handle timeout, HTTP error and decode error separately; never silently return empty results.

</details>

---

## Day 027 — Methods and resource semantics

**Understand:** GET reads, POST creates, PUT replaces, PATCH partially updates, DELETE removes. Idempotency concerns repeated effects.

**Trace this example:**

```text
PATCH /incidents/42 {"state":"resolved"}
```

**Your independent exercise:** Specify methods/statuses for create, list, retrieve, update and delete; explain safe retries.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

POST normally not idempotent; GET safe; PUT should be idempotent. Do not retry arbitrary POST without safeguards.

</details>

---

## Day 028 — Authentication and secrets

**Understand:** Credentials belong in environment or secret stores. Authentication identifies callers; authorization limits permissions.

**Trace this example:**

```text
headers={'Authorization':f'Bearer {token}'}
```

**Your independent exercise:** Read a fake token from env, fail clearly if absent, redact it from logs, test 401/403 with mock responses.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Never hard-code or print token; fail fast on missing configuration.

</details>

---

## Day 029 — API integration exercise

**Understand:** Integration uses a client boundary, validation and transformation. Mock external dependency for repeatable tests.

**Trace this example:**

```text
def load(client): return normalize(client.list_incidents())
```

**Your independent exercise:** Build fake client returning 3 incident records, normalize required fields, report malformed record.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Valid records preserve IDs/statuses; malformed rows produce explicit policy. No real HTTP required.

</details>

---

## Day 030 — Week 5 closed-book assessment

**Understand:** Assessment: combine HTTP semantics, errors and JSON extraction without copying guided code.

**Trace this example:**

```text
Fixture: {'data':{'items':[{'id':1},{'id':2}]}}
```

**Your independent exercise:** Implement client wrapper with timeout, bearer token, status and payload validation; tests for success and failure.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

IDs [1,2]; failures distinguish 401,429,timeout,invalid JSON. No exposed secrets. Apply rubric.

</details>

---

## Day 031 — Pagination

**Understand:** Pagination is a loop with a termination condition. Page/offset and cursor designs differ; guard repeated cursors.

**Trace this example:**

```text
while cursor is not None: ... # fetch, yield, update cursor
```

**Your independent exercise:** Mock pages [1,2], [3], [] or cursor a→b→None; test repeated cursor.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Return [1,2,3] once; stop on terminal cursor; detect cycles and bound pages.

</details>

---

## Day 032 — Timeouts, backoff and rate limits

**Understand:** Retries target transient failures; exponential backoff plus jitter reduces synchronized load. Bound attempts.

**Trace this example:**

```text
delay=min(cap,base*2**attempt) # add jitter; respect Retry-After
```

**Your independent exercise:** With fake sleep and responses 429,503,200, implement max 3 attempts; test permanent 400.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Third succeeds; 400 not retried; record attempt count; do not sleep in unit tests.

</details>

---

## Day 033 — Webhook basics

**Understand:** Webhooks push events to your endpoint instead of polling. Acknowledge quickly and process safely.

**Trace this example:**

```text
POST /webhook {'event_id':'e1','type':'incident.created'}
```

**Your independent exercise:** Design handler that validates an event and puts it in a fake processing queue; return suitable status.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Return 202 for accepted async work; malformed payload rejected. Never claim completed work at acceptance.

</details>

---

## Day 034 — Webhook integrity and dedupe

**Understand:** Integrity checks verify raw request bytes and shared secret; constant-time signature comparison; replay defense.

**Trace this example:**

```text
hmac.compare_digest(expected_signature, received_signature)
```

**Your independent exercise:** Generate local test signature, mutate body and replay same event ID. Verify reject/dedupe behavior.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Valid accepted, tampered rejected, duplicate does not trigger second effect. Sign raw bytes, not reformatted JSON.

</details>

---

## Day 035 — Resilient integration

**Understand:** Workflow integration links intake, validation, dedupe and processing. Distinguish transport acceptance from processing outcome.

**Trace this example:**

```text
event→validate→dedupe→persist→dispatch
```

**Your independent exercise:** Connect mock webhook, retrying API client and incident transform. Inject duplicate and transient failure.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

One durable effect per event, retry bounded, errors visible; document failure path.

</details>

---

## Day 036 — Week 6 closed-book assessment

**Understand:** Weekly assessment tests reliable data ingestion and duplicate-safe event processing.

**Trace this example:**

```text
Pages: a=[1,2], b=[3]; event e1 delivered twice.
```

**Your independent exercise:** Build paginated mock fetcher and signed webhook handler with retry policy and tests.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

IDs [1,2,3]; e1 once; reject bad signature; no retry for 400; score rubric.

</details>

---

## Day 037 — Backend and FastAPI

**Understand:** FastAPI maps routes to functions and serializes response; use correct methods and status codes.

**Trace this example:**

```text
@app.get('/health')
def health(): return {'status':'ok'}
```

**Your independent exercise:** Create local health and incidents endpoints; test 200 and 404 using TestClient.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Health returns status ok; missing incident 404; distinguish server health from dependency readiness.

</details>

---

## Day 038 — Pydantic models

**Understand:** Pydantic models define typed boundaries. Validate input constraints and avoid permissive defaults for required data.

**Trace this example:**

```text
class Incident(BaseModel):
    id: int
    status: Literal['open','resolved']
```

**Your independent exercise:** Test valid incident, unknown status and missing ID; return structured validation error.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Valid object accepted; invalid request 422 via FastAPI defaults. Pin compatible FastAPI/Pydantic versions.

</details>

---

## Day 039 — Routing and dependency injection

**Understand:** Route handlers should delegate business logic to a service and persistence to repository boundary.

**Trace this example:**

```text
route→service.resolve(id)→repository.update(id)
```

**Your independent exercise:** Separate list/get/resolve routes and fake repo; test not-found and illegal transition.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Resolved incident returned; unknown ID 404; forbidden transition explicit. Avoid SQL in route.

</details>

---

## Day 040 — API testing

**Understand:** API tests exercise request, validation, response and errors without starting a network server.

**Trace this example:**

```text
client=TestClient(app); assert client.get('/health').status_code==200
```

**Your independent exercise:** Add create, retrieve, invalid payload, missing ID and auth tests using dependency override.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Tests isolated with fresh fake repository; assert response body as well as status.

</details>

---

## Day 041 — API security and configuration

**Understand:** Security layers include input validation, access controls, secret management, rate limits and redaction.

**Trace this example:**

```text
Depends(require_api_key) # verify securely
```

**Your independent exercise:** Protect mutation endpoint with fake API key; test missing/wrong/right key. Document rate limit boundary.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Unauthorized requests cannot mutate data; correct key succeeds. Do not rely on client-side checks.

</details>

---

## Day 042 — Week 7 closed-book assessment

**Understand:** Assessment: implement a small local API independently with validation and testable service layer.

**Trace this example:**

```text
POST /incidents; GET /incidents/{id}; PATCH /incidents/{id}
```

**Your independent exercise:** Build CRUD subset with models, auth, missing record, invalid request and pytest tests.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Expected 201/200/404/422 plus auth policy; no actual DB required. Apply weekly rubric.

</details>

---

## Day 043 — SQL and PostgreSQL

**Understand:** Relational schema models keys, constraints and transactions. SQL aggregation is useful for operational reporting.

**Trace this example:**

```text
SELECT server, COUNT(*) FROM incidents GROUP BY server;
```

**Your independent exercise:** Given A,A,B, group counts; design incident table with unique event_id and timestamp, test duplicate.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

A=2 B=1; unique constraint prevents duplicate event. Parameterize queries, never interpolate input.

</details>

---

## Day 044 — MongoDB

**Understand:** Document stores represent nested records. Atomic upsert with a unique key can make ingestion idempotent.

**Trace this example:**

```text
UpdateOne({'event_id':eid},{'$set':doc},upsert=True)
```

**Your independent exercise:** Use fake collection or local test DB to insert/update duplicate event and aggregate by status.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

One document per event; unique index needed to prevent races; avoid production DB and unbounded reads.

</details>

---

## Day 045 — n8n workflow basics

**Understand:** n8n workflows connect triggers and nodes. Map data explicitly and design failure branches.

**Trace this example:**

```text
Manual Trigger → Edit Fields → HTTP Request → IF → log
```

**Your independent exercise:** Build local/test workflow with synthetic incident payload, success/failure branch and exported sanitized JSON.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Correct ID/status mapping; failed response routes to error branch. Remove credentials from export.

</details>

---

## Day 046 — Docker fundamentals

**Understand:** Docker packages dependencies and execution; containers are disposable; persistent data needs volumes.

**Trace this example:**

```text
FROM python:3.12-slim
WORKDIR /app
# copy pinned deps, install, copy app, run
```

**Your independent exercise:** Build a local image with requirements and app; expose test port and verify health; use env for secrets.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Image runs reproducibly; port mapping works; no secrets in image layers. Pin actual tested dependencies.

</details>

---

## Day 047 — Integrate incident management P2

**Understand:** P2 integrates an API, durable incident storage and orchestration. Define exact side effects and dedupe policy.

**Trace this example:**

```text
webhook→API→validated storage→workflow→report
```

**Your independent exercise:** Demo synthetic incident created twice, one transient API failure and resolved state. Test end-to-end.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

One incident record/effect, bounded retry, clear error path; reproducible local run instructions.

</details>

---

## Day 048 — Phase 2 milestone

**Understand:** Milestone requires deployment-quality evidence and independent debugging.

**Trace this example:**

```text
Variant: add severity filter to GET /incidents.
```

**Your independent exercise:** Run P2 from clean setup; add filter, test invalid value and explain storage/HTTP tradeoffs.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Mandatory tests pass, score ≥80, independence ≥14/20. Preserve revision notes if not met.

</details>

---

