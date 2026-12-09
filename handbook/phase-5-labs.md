# Phase 5 | Concept lab handbook

[Home](../README.md) · [Day-by-day plan](../roadmap/phase-5.md) · [Assessments](../assessments/README.md)

Use alongside the daily plan. These new worked concept labs are supplementary teaching material, not a recovered historical lesson transcript. Run only synthetic/local examples; install dependencies when needed, verify versions, and never use production credentials. Attempt the lab before opening the answer. SQL and conceptual examples are marked by their syntax; examples with external dependencies need a local test environment.

## Week 17 — Graphs and workflow state

### Understand before coding

Graph nodes are steps with explicit state; conditional edges choose path. Deterministic steps are preferable for predictable rules. Bound loops and model calls.

### Guided example

```python
# Conceptual node (wire using installed LangGraph docs)
def classify(state):
    status=state['status']
    return {'route':'pending' if status==202 else 'diagnose'}
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Build graph classify -> pending or diagnose -> terminal. Test unknown status and simulated restart using checkpoint.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

Each route reaches terminal, no infinite loop. Persist run ID and checkpoint; resume without replaying completed effect.

</details>

### Debugging traps

State update/merge semantics depend on framework. Use version-specific docs, not guessed imports.

### Tutor prompt

> Teach Week 17 concept lab: Graphs and workflow state. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 5 daily plan](../roadmap/phase-5.md)

---

## Week 18 — Tools, memory and execution boundaries

### Understand before coding

A tool contract defines inputs, output, errors and permissions. Model-generated arguments are untrusted; validate before invoking. Run state is different from durable cross-run memory.

### Guided example

```python
def lookup_queue(queue_id: int):
    if type(queue_id) is not int or queue_id < 1:
        raise ValueError('invalid queue')
    return {'queue_id':queue_id,'status':429}
TOOLS={'lookup_queue': lookup_queue}
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Simulate valid lookup, unknown tool, bad ID, timeout, and two parallel run IDs. Record structured trace.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

Allowlisted read-only tool invoked only for validated arguments; isolated run state and bounded calls; safe timeout.

</details>

### Debugging traps

Never use eval on model text. Don't persist secrets or unbounded conversation history.

### Tutor prompt

> Teach Week 18 concept lab: Tools, memory and execution boundaries. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 5 daily plan](../roadmap/phase-5.md)

---

## Week 19 — MCP and integration

### Understand before coding

Model Context Protocol links hosts/clients and servers via standardized capabilities such as tools, resources and prompts. It is not itself the agent decision engine.

### Guided example

```text
Tool contract: lookup_incident(event_id: str) -> {status, evidence_id}
Host/client discovers capabilities; server validates request and returns synthetic evidence.
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Use current official MCP SDK docs for a local read-only server; connect compatible client and simulate unavailable server.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

Discovery and invocation evidenced or explicitly labeled mock; malformed ID rejected; no write capabilities.

</details>

### Debugging traps

Tool descriptions/results may contain untrusted instructions. Restrict credentials and server access.

### Tutor prompt

> Teach Week 19 concept lab: MCP and integration. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 5 daily plan](../roadmap/phase-5.md)

---

## Week 20 — Approval and idempotency

### Understand before coding

An approval must bind to exact action, validated parameters, identity and expiry. Idempotency keys identify intended effects. Uncertain outcomes require reconciliation, not blind replay.

### Guided example

```python
import hashlib,json
def action_hash(action):
    return hashlib.sha256(json.dumps(action,sort_keys=True,separators=(',',':')).encode()).hexdigest()
assert action_hash({'queue':7})!=action_hash({'queue':8})
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Simulate approval for queue 7; alter target to 8, expire approval, then retry the same approved action ID.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

Changed/expired/rejected actions denied; duplicate action ID has no second effect. Crash after effect marked uncertain and reconciled.

</details>

### Debugging traps

Hash alone is not authorization. Authenticate approver and store approval state securely.

### Tutor prompt

> Teach Week 20 concept lab: Approval and idempotency. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 5 daily plan](../roadmap/phase-5.md)

---

