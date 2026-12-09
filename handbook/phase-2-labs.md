# Phase 2 | Concept lab handbook

[Home](../README.md) · [Day-by-day plan](../roadmap/phase-2.md) · [Assessments](../assessments/README.md)

Use alongside the daily plan. These new worked concept labs are supplementary teaching material, not a recovered historical lesson transcript. Run only synthetic/local examples; install dependencies when needed, verify versions, and never use production credentials. Attempt the lab before opening the answer. SQL and conceptual examples are marked by their syntax; examples with external dependencies need a local test environment.

## Week 5 — HTTP request lifecycle

### Understand before coding

HTTP separates transport status, headers and body from business status. GET requests are typically safe; a POST may change state. Authentication establishes identity, authorization permits an action.

### Guided example

```python
# Install requests; use a local test endpoint or mock.
import requests
r = requests.get('http://localhost:8000/health', timeout=5)
r.raise_for_status()
print(r.json())
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Mock responses 200 JSON, 202 pending, 401, 403 and malformed JSON. Design a client function with timeout and explicit status handling.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

200 parsed; 202 pending by contract; 401 missing/invalid credentials; 403 not authorized; invalid JSON reported separately. Tests mock transport.

</details>

### Debugging traps

response.json() returns parsed data, not Response. Never log bearer tokens or retry every status.

### Tutor prompt

> Teach Week 5 concept lab: HTTP request lifecycle. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 2 daily plan](../roadmap/phase-2.md)

---

## Week 6 — Pagination, webhooks and retries

### Understand before coding

A cursor is server-issued continuation state. Webhooks deliver events asynchronously; retries may duplicate events. Backoff reduces contention, idempotency makes repeat processing safe.

### Guided example

```python
def pages(fetch):
    cursor, seen = None, set()
    for _ in range(20):
        items, cursor = fetch(cursor)
        yield from items
        if cursor is None: return
        if cursor in seen: raise ValueError('cursor loop')
        seen.add(cursor)
    raise RuntimeError('page limit')
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Fake first page [1,2] cursor x, second [3] no cursor; simulate repeat cursor and 429 Retry-After. Deduplicate webhook event e1.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

[1,2,3]; loop rejected; bounded delay and attempts; repeated e1 processed once. Verify HMAC against raw body with constant-time comparison.

</details>

### Debugging traps

Do not retry non-idempotent POST blindly after timeout. Store unique event ID durably.

### Tutor prompt

> Teach Week 6 concept lab: Pagination, webhooks and retries. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 2 daily plan](../roadmap/phase-2.md)

---

## Week 7 — API design and schemas

### Understand before coding

FastAPI routes translate requests to service calls. Pydantic validates structure and constraints; it does not authorize a user. Keep persistence behind a replaceable repository interface.

### Guided example

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field
app = FastAPI()
class Event(BaseModel):
    count: int = Field(ge=0)
@app.post('/events', status_code=201)
def create(event: Event):
    return event
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Run uvicorn app:app locally. Send count 3, -1, missing field. Add fake storage and GET by ID.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

201 for valid data, 422 for invalid data under default FastAPI validation; missing ID 404. Unauthorized write has no effect.

</details>

### Debugging traps

Don't put DB credentials in source. Use auth dependency, test app with injected fake repository.

### Tutor prompt

> Teach Week 7 concept lab: API design and schemas. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 2 daily plan](../roadmap/phase-2.md)

---

## Week 8 — Persistence and workflows

### Understand before coding

Relational constraints protect integrity; MongoDB stores documents with flexible schema but still needs validation/indexes. A Docker image defines environment, volume persists data. n8n orchestrates triggers and steps.

### Guided example

```sql
CREATE TABLE incidents (
 id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
 event_id TEXT NOT NULL UNIQUE,
 server TEXT NOT NULL,
 status INTEGER NOT NULL
);
SELECT server, COUNT(*) FROM incidents GROUP BY server;
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Use P2: insert e1 twice, process webhook to durable record then mock notification. Create n8n trigger → HTTP → IF; run local Docker compose.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

One e1 record, one mock notification, persistence after restart; invalid auth rejected. Explain outbox pattern and show query plan.

</details>

### Debugging traps

A check-then-insert race is not reliable dedupe; use unique constraint. Separate container filesystem from volume.

### Tutor prompt

> Teach Week 8 concept lab: Persistence and workflows. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 2 daily plan](../roadmap/phase-2.md)

---

