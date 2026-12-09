# Day 002 — Functions and modular programming

[Home](../README.md) · [Phase 1](../roadmap/phase-1.md) · [Progress](../PROGRESS.md) · [Day 1.1 revision](../notes/day-01-1-python-revision.md)

> **Current lesson — in progress, not assessed.** This is a newly expanded lesson, not a verbatim recovered Day 2 transcript. Your last passed assessment was Day 1.1 (97/100). Work through the diagnostic, then resume at the first unresolved task. Do not read solutions before attempting.

## 120-minute plan

| Time | Activity | Output |
| --- | --- | --- |
| 0–10 min | Diagnostic | Explain dictionary path and function return |
| 10–25 min | Concept | Functions, parameters, arguments, scope, defaults, imports |
| 25–55 min | Guided example | Pure aggregation function + reporting boundary |
| 55–100 min | Independent coding | Modular incident reporter |
| 100–120 min | Tests, interview, assessment | Evidence and next step |

## Diagnostic

Given `result = {"A": {"total": 3}}`, explain why `result.get("total", 0)` returns 0 and how to increase A's total by 1. Then explain what a function returns if it reaches the end without a return statement.

<details><summary>Check after answering</summary>

The outer keys are server names. Use `result["A"]["total"] += 1`. A function with no explicit return produces `None`. If either is unclear, revisit Day 1.1 before continuing.

</details>

## 1. What is a function?

A function is a named reusable unit of behavior. Parameters describe the input it accepts; arguments are the actual values passed at call time. The body executes when called. A return value is passed back to the caller. Printing a value is a side effect, not a return.

```python
def success_rate(success, total):
    if total == 0:
        return None
    return success / total * 100

rate = success_rate(3, 4)
assert rate == 75.0
assert success_rate(0, 0) is None
```

Trace: arguments 3 and 4 bind to parameters; condition is false; expression evaluates to 75.0; return ends function; caller assigns rate. An empty group has no meaningful rate. In real code validate total and success (nonnegative and success <= total).

```python
def bad_rate(success, total):
    print(success / total * 100)

value = bad_rate(3, 4)  # prints 75.0, value is None
```

A calculation function should return a value so tests and other functions can use it. Printing belongs in the presentation layer.

### Practice A

Write `is_success(status)` that returns True for 200 and False otherwise for this exercise only. Test 200, 429, 202. Explain why 202 is not necessarily a real HTTP failure: it means accepted and may still be pending.

## 2. Parameters, arguments and defaults

```python
def classify(status, success_code=200):
    return status == success_code

assert classify(200)
assert not classify(201)
assert classify(status=201, success_code=201)
```

Positional arguments bind by order; keyword arguments bind by name. A default fills an omitted argument. A function may also use keyword-only parameters to make meaningful options explicit:

```python
def format_report(server, *, include_count=True):
    return f"{server}: report" if include_count else server
```

Calling `format_report("A", False)` raises TypeError because include_count is keyword-only. Calling `format_report("A", include_count=False)` works.

### Mutable default trap

```python
def add_bad(item, values=[]):
    values.append(item)
    return values

print(add_bad("A"))  # ['A']
print(add_bad("B"))  # ['A', 'B'] — unexpected shared list
```

Default expressions run once at function definition, not on each call. A list is mutable, so both calls can reference the same object. Use None as a sentinel if omission should create a new list:

```python
def add(item, values=None):
    if values is None:
        values = []
    values.append(item)
    return values

assert add("A") == ["A"]
assert add("B") == ["B"]
```

This intentionally mutates a list explicitly passed by a caller; if mutation is not desired, copy it first. The same reasoning applies to dictionary defaults.

### Practice B

Fix `def collect(record, result={}): ...` so independent calls cannot share state. Explain why using `result = result or {}` is not equivalent when caller passes an empty dict they expect to be modified.

## 3. Scope and references

Python resolves names through local, enclosing, global and built-in scopes (LEGB). A variable assigned in a function is generally local unless explicitly declared global/nonlocal. Avoid global mutable data for independent automation runs.

```python
total = 100

def add_count(count):
    total = count + 1
    return total

assert add_count(3) == 4
assert total == 100
```

Objects can still be shared by references, even when names are local:

```python
def bump(group):
    group["total"] += 1

data = {"A": {"total": 1}}
bump(data["A"])
assert data["A"]["total"] == 2
```

If you assign `group = data["A"]`, both names refer to the same dictionary. Mutating it affects the original; rebinding group to another dictionary does not.

## 4. Pure logic and modular architecture

An automation script often has four boundaries: extraction (external I/O), transformation (pure logic), reporting (formatting) and orchestration (coordination). Separate them so the aggregation can be tested without API, database or file access.

```mermaid
flowchart LR
 A[Source fixture] --> B[extract]
 B --> C[aggregate]
 C --> D[format_report]
 D --> E[main prints output]
```

Guided example: keep a function's input and output explicit.

```python
def aggregate_counts(records):
    counts = {}
    for record in records:
        server = record["server"]
        counts[server] = counts.get(server, 0) + record["count"]
    return counts

def format_report(counts):
    lines = [f"{server}: {count}" for server, count in sorted(counts.items())]
    return "\n".join(lines)

def main():
    rows = [{"server": "A", "count": 3}, {"server": "A", "count": 4}]
    print(format_report(aggregate_counts(rows)))

if __name__ == "__main__":
    main()
```

Expected output: `A: 7`. The aggregator has no I/O and fresh state each call. Formatting returns a string. The main guard runs orchestration when executing this file directly, not when importing its functions into tests.

Suggested layout for practice:

```text
day-002/
├── main.py            # orchestration
├── reporting.py       # extract/aggregate/format
└── test_reporting.py  # independent tests
```

Move the pure functions into reporting.py. Import them from main.py with `from reporting import aggregate_counts, format_report`. Run `python main.py` and `python -m pytest -q` (install pytest in a virtual environment). You may instead start with standard Python assertions if pytest is not yet installed; formal testing is covered in Week 3.

## 5. Independent practical — modular incident reporter

**Timebox:** 45 minutes. Write this yourself before opening the answer. Use synthetic records:

```python
records = [
    {"server": "A", "status": 200},
    {"server": "B", "status": 429},
    {"server": "A", "status": 500},
    {"server": "A", "status": 200},
    {"server": "B", "status": 202},
]
```

### Requirements

- Implement `extract_records(payload)` returning the list under payload["data"]["records"]; validate that it is a list. Missing required keys must fail clearly.
- Implement `aggregate_records(records, success_code=200)` returning one nested dictionary per server with total, success and failed.
- For this exercise only, classify non-200 as failed; explain how actual status semantics should be refined later.
- Implement `format_report(summary)` returning a deterministic string sorted by server; empty returns "No records".
- Implement `main()` to orchestrate extract → aggregate → format and print; use main guard.
- Keep pure logic free of print, files and network. Do not modify input, share mutable state or rely on globals.
- Test 5 normal rows, empty input, repeated independent calls, invalid records and a different success_code. If defining stricter schema, document it.

Expected output summary:

```python
{"A": {"total": 3, "success": 2, "failed": 1},
 "B": {"total": 2, "success": 0, "failed": 2}}
```

Expected formatted output:

```text
A: total=3, success=2, failed=1
B: total=2, success=0, failed=2
```

### Hints (open only if stuck)

<details><summary>Hint 1 — split the problem</summary>

Extract the list first. Solve the grouping function with one record, then two records with same server. Finally format the resulting dictionary, not the raw records.

</details>
<details><summary>Hint 2 — initialize once</summary>

Initialize a group's metrics to zero if its server is absent. Use a variable referencing the inner dictionary. Increment total and exactly one status counter per row.

</details>
<details><summary>Reference implementation — open after your attempt</summary>

```python
def extract_records(payload):
    rows = payload["data"]["records"]
    if not isinstance(rows, list):
        raise TypeError("records must be a list")
    return rows

def aggregate_records(records, success_code=200):
    result = {}
    for row in records:
        server, status = row["server"], row["status"]
        if not isinstance(server, str) or not server or type(status) is not int:
            raise ValueError("invalid server/status")
        group = result.setdefault(server, {"total": 0, "success": 0, "failed": 0})
        group["total"] += 1
        if status == success_code:
            group["success"] += 1
        else:
            group["failed"] += 1
    return result

def format_report(summary):
    if not summary:
        return "No records"
    return "\n".join(
        f"{server}: total={g['total']}, success={g['success']}, failed={g['failed']}"
        for server, g in sorted(summary.items())
    )

def main():
    payload = {"data": {"records": [
        {"server": "A", "status": 200},
        {"server": "B", "status": 429},
        {"server": "A", "status": 500},
        {"server": "A", "status": 200},
        {"server": "B", "status": 202},
    ]}}
    records = extract_records(payload)
    print(format_report(aggregate_records(records)))

if __name__ == "__main__":
    main()
```

The group is initialized once; its reference points to the exact server metrics. Aggregation expected O(n) time/O(k) space. Formatting sorting is O(k log k) plus output size. The caller controls success_code and the input is unchanged. Missing required keys raise KeyError; malformed types raise the explicitly chosen errors.

</details>

## 6. Tests and debugging

```python
from reporting import aggregate_records, extract_records, format_report

def test_aggregate():
    rows = [{"server": "A", "status": 200}, {"server": "A", "status": 429}]
    assert aggregate_records(rows) == {"A": {"total": 2, "success": 1, "failed": 1}}
    assert aggregate_records([]) == {}
    assert aggregate_records(rows, success_code=429)["A"]["success"] == 1
    assert aggregate_records(rows[:1])["A"]["total"] == 1
    assert rows == [{"server": "A", "status": 200}, {"server": "A", "status": 429}]

def test_empty_report():
    assert format_report({}) == "No records"

def test_invalid_extract():
    import pytest
    with pytest.raises(TypeError):
        extract_records({"data": {"records": {}}})
```

| Symptom | Cause | Fix |
| --- | --- | --- |
| print shows value but assignment is None | Function prints instead of returning | Return calculated value |
| UnboundLocalError | Assignment marks name local before it is read | Pass input explicitly; avoid global mutation |
| Counters grow across runs | Global state or mutable default | Create fresh local result |
| Test imports execute report | Top-level I/O | Main guard |
| Summary only includes first record | Early return inside loop | Return after loop |
| Group count reset | Reinitialization or outer-key access | Initialize once and update current group |

## 7. Interview drill — answer aloud before reveal

<details><summary>What is the difference between parameters and arguments?</summary>

Parameters are names in the function definition; arguments are values supplied at call time. Defaults are used when the corresponding argument is omitted.

</details>
<details><summary>Why is a mutable default dangerous?</summary>

It is evaluated once when the function is defined. Calls can share and mutate the same object, leaking state across runs. Use None or create fresh local state.

</details>
<details><summary>What does the main guard do?</summary>

When run directly, module __name__ is "__main__"; when imported, it is the module name. Guarding orchestration prevents unexpected side effects in tests/imports.

</details>
<details><summary>How would you refactor a 500-line automation script?</summary>

Identify I/O boundaries and pure transformations; write characterization tests, extract small functions with explicit contracts, separate config and orchestration, migrate incrementally, preserve error and logging behavior.

</details>
<details><summary>Why not use global counters?</summary>

They cause hidden coupling, state leakage and concurrency issues. Return results and pass dependencies explicitly; durable shared state should use an intentional storage/concurrency design.

</details>

## 8. Completion gate and mentor prompt

- [ ] Diagnostic answered without help.
- [ ] Explain returns/defaults/scope/main guard.
- [ ] Submit independent solution before reading reference.
- [ ] Tests pass or provide actual failing output for revision.
- [ ] Explain one dry run and complexity.
- [ ] Mentor records evidence, score and weak areas; only then move to Day 3.

Use 100-point rubric from [assessments](../assessments/README.md). Proposed pass >=80 and independent >=14/20 with correctness tests; record actual score separately in PROGRESS.md. Do not count reading this page as completion.

> Act as my mentor for Day 2 using this lesson. First ask me the diagnostic questions one at a time. Teach any gaps in return values, scope and mutable defaults. Then give me the independent modular incident reporter requirements and expected outputs without revealing solutions. Wait for my code, trace my implementation, ask me to fix mistakes and request actual test results. Score the submission with the repository rubric, give one interview question and save a detailed Markdown session report with the precise next task.
