# Phase 1 | Concept lab handbook

[Home](../README.md) · [Day-by-day plan](../roadmap/phase-1.md) · [Assessments](../assessments/README.md)

Use alongside the daily plan. These new worked concept labs are supplementary teaching material, not a recovered historical lesson transcript. Run only synthetic/local examples; install dependencies when needed, verify versions, and never use production credentials. Attempt the lab before opening the answer. SQL and conceptual examples are marked by their syntax; examples with external dependencies need a local test environment.

## Week 1 — Python mental models

### Understand before coding

Lists preserve order; sets track membership; dictionaries map keys to values. Each function owns its inputs and returns an output. A nested dictionary is group → metric; use a tuple when two fields define identity.

### Guided example

```python
seen=set(); unique=[]
for x in [3,7,3]:
    if x not in seen:
        seen.add(x); unique.append(x)
assert unique == [3,7]
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

A/1 count 3, B/1 count 5, A/1 count 4. Group by server and queue; count occurrences and reject negative counts. Then refactor into pure functions.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

A/1 total 7 occurrences 2; B/1 total 5 occurrences 1. Empty input returns {}; wrong-level metric access silently loses prior totals. Explain O(n) expected time and O(k) memory.

</details>

### Debugging traps

Using list membership repeatedly is quadratic in worst case; mutable default [] persists across calls; return inside loop stops early.

### Tutor prompt

> Teach Week 1 concept lab: Python mental models. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 1 daily plan](../roadmap/phase-1.md)

---

## Week 2 — Files, objects, configuration

### Understand before coding

A class bundles state and behavior. Inject dependencies rather than create network clients in constructors. Serialize domain values at boundaries. A context manager closes a file even when an exception occurs.

### Guided example

```python
from pathlib import Path
import json
p = Path('fixture.json')
p.write_text(json.dumps([{'count': 3}]), encoding='utf-8')
rows = json.loads(p.read_text(encoding='utf-8'))
assert rows[0]['count'] == 3
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Create a Reporter whose source is injected; read synthetic JSON, validate integer counts and write CSV with headers; use a temp directory.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

For [{count:3},{count:4}] output count header and two rows, or an explicitly documented total 7. Invalid JSON raises a clear error; test empty input. Never expose .env.

</details>

### Debugging traps

Avoid shared mutable class attributes, implicit current-working-directory paths and broad except blocks. Use pathlib and explicit file encoding.

### Tutor prompt

> Teach Week 2 concept lab: Files, objects, configuration. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 1 daily plan](../roadmap/phase-1.md)

---

## Week 3 — Debugging, tests and Git

### Understand before coding

A unit test verifies a narrow behavior; integration tests exercise boundaries. A regression test reproduces a bug before the fix. Git records snapshots; staging selects what goes into a commit.

### Guided example

```python
def total(rows):
    return sum(r['count'] for r in rows)
def test_total():
    assert total([{'count': 3}, {'count': 4}]) == 7
    assert total([]) == 0
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Write tests for empty, normal, duplicate and invalid records. Change function to incorrectly return after first row, observe failure, fix and commit.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

pytest shows regression test failing before fix and passing after. git diff shows only intentional change; commit message explains why.

</details>

### Debugging traps

Logging whole API responses leaks data. Mock external calls; don't mistake code coverage for correctness.

### Tutor prompt

> Teach Week 3 concept lab: Debugging, tests and Git. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 1 daily plan](../roadmap/phase-1.md)

---

## Week 4 — Monitoring/reporting pipeline

### Understand before coding

Separate collection, validation, aggregation and delivery. Failure of one server should be represented as an explicit error instead of fabricating zero workload. Correlation IDs tie together a run.

### Guided example

```python
def summarize(rows):
    out = {}
    for r in rows:
        k = r['server']
        out[k] = out.get(k, 0) + r['count']
    return out
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Use P1 fixtures: A count 5 and 7, B count 2; server C timeout. Write a report and simulate two scheduler invocations.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

A 12, B 2, C unavailable; no partial overwrite. Demonstrate lock, nonzero failure exit policy and redacted logs.

</details>

### Debugging traps

Do not report 202 as completed; don't double count duplicate events without a defined identity.

### Tutor prompt

> Teach Week 4 concept lab: Monitoring/reporting pipeline. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 1 daily plan](../roadmap/phase-1.md)

---

