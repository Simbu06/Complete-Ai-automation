# Phase 1 — Day-by-day guided practice

[Home](../README.md) · [Roadmap](../roadmap/phase-1.md) · [Concept labs](phase-1-labs.md) · [Full Day 2 tutorial](../lessons/day-002-functions.md)

Each daily card adds a specific mental model, example, exercise and self-check. These are newly authored study notes, not completed sessions. Study alongside the roadmap and weekly labs. Examples with omitted setup are illustrative snippets; implement complete runnable code in your own project. Hide answers until after attempting. No real production data.

## Day 001 — Python collections, loops, hashing

**Understand:** Choose list, set, tuple or dict by access pattern. A hashable tuple can represent a composite group key.

**Trace this example:**

```text
seen=set(); out=[]; then append only unseen IDs.
```

**Your independent exercise:** Deduplicate [8,3,8,4,3] preserving order, then count {200,429,200}.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

[8,3,4]; {200:2,429:1}. Expected O(n) using set/dict; don't use a list as a key.

</details>

---

## Day 002 — Functions and modular programming

**Understand:** A function separates calculation from I/O. Defaults evaluate once; return is not print. Read the full Day 2 lesson.

**Trace this example:**

```text
def total(rows): return sum(r['count'] for r in rows)
```

**Your independent exercise:** Implement the modular incident reporter in the full lesson; test consecutive independent calls and optional success_code.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Sample A=(3,2,1), B=(2,0,2) for total/success/failed. Use fresh local dict, main guard and return values.

</details>

---

## Day 003 — Conditionals, iteration and comprehensions

**Understand:** A comprehension maps/filter items; a loop is preferable when branches or error handling need clarity.

**Trace this example:**

```text
[r['queueid'] for r in rows if r['status'] == 429]
```

**Your independent exercise:** Rows [(1,200),(2,429),(3,500),(4,429)]. Return 429 queue IDs and a dictionary keyed by ID with status strings; preserve order.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

[2,4]; dict maps 1: '200', 2: '429', 3:'500', 4:'429'. Watch condition placement and duplicate dictionary keys.

</details>

---

## Day 004 — Errors and input validation

**Understand:** Validate the data contract before computing. Missing required fields are errors; optional defaults do not replace explicit None.

**Trace this example:**

```text
if type(count) is not int or count < 0: raise ValueError('invalid count')
```

**Your independent exercise:** Test count=3, -1, None, '3', True and missing count. Choose explicit reject policy for malformed rows.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Only 3 accepted by strict integer contract; bool is subclass of int, so type check rejects True. Missing required key should fail, not become zero.

</details>

---

## Day 005 — Independent operational exercise

**Understand:** Define occurrence vs count; percentage denominator is number of events, not summed workload. Group by server and queue.

**Trace this example:**

```text
key=(r['server'],r['queueid']); group=result.setdefault(key,{'total':0,'success':0})
```

**Your independent exercise:** A/1 statuses 200,429; B/1 status 200. Compute successes, failures, occurrences, duplicate count and rate.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

A total2 success1 failure1 dup1 rate50%; B total1 success1 failure0 dup0 rate100%. Distinct servers cannot merge.

</details>

---

## Day 006 — Week 1 closed-book assessment

**Understand:** Closed-book assessment: write from a blank file, not from guided solutions. Explain lookup complexity and mutable defaults.

**Trace this example:**

```text
Input: A/7 count 4, B/7 count 6, A/7 count 2.
```

**Your independent exercise:** Implement aggregate(records) with composite key, totals/occurrences, validation, tests and explanation within time.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

A/7 total6 occurrences2, B/7 total6 occurrences1. Empty -> {}; malformed raises. Average O(n), O(k) space. Apply weekly rubric.

</details>

---

## Day 007 — Classes and objects

**Understand:** A class creates instances with their own attributes. __init__ initializes object state, methods receive self.

**Trace this example:**

```text
class ServerConfig:
    def __init__(self,name): self.name=name
    def label(self): return self.name.upper()
```

**Your independent exercise:** Create two ServerConfig instances, each with distinct name and timeout; test label and no shared state.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

A label 'A'; B label 'B'; changing A timeout must not change B. Avoid mutable class attributes for per-instance state.

</details>

---

## Day 008 — Composition and encapsulation

**Understand:** Composition gives a service replaceable dependencies. Keep collection and transformation distinct.

**Trace this example:**

```text
class Monitor:
    def __init__(self,source): self.source=source
    def run(self): return self.source()
```

**Your independent exercise:** Inject a fake collector returning [{'count':2}] and another raising TimeoutError. Test success and failure path.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Success returns fixture; timeout handled per documented policy; no real network. Prefer injectable function/class to inherited connection.

</details>

---

## Day 009 — JSON and CSV

**Understand:** JSON objects/arrays become dict/list; CSV is tabular text. Use explicit headers and encoding.

**Trace this example:**

```text
import json,csv
rows=json.loads('[{"queueid":1,"count":2}]')
```

**Your independent exercise:** Export two synthetic rows to CSV with queueid,count headers; read back, convert count from text and test invalid JSON.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

CSV header queueid,count then 1,2 etc. CSV fields are strings on read; JSON decode failure must not silently yield empty data.

</details>

---

## Day 010 — Files and paths

**Understand:** Pathlib composes paths; with closes files; temp-file + replace avoids partial output.

**Trace this example:**

```text
from pathlib import Path
with Path('sample.txt').open('w',encoding='utf-8') as f:
    f.write('hello')
```

**Your independent exercise:** Use temporary directory to write report.tmp then replace report.csv; simulate failure before replace.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Old report remains if write fails; replace on same filesystem after successful write. Don't rely on caller working directory.

</details>

---

## Day 011 — Package structure and configuration

**Understand:** Modules encapsulate functions; dependencies are installed into isolated environments; config comes from env.

**Trace this example:**

```text
import os
mode=os.getenv('APP_MODE','demo')
```

**Your independent exercise:** Create src/reporting.py, tests/, .gitignore, .env.example and requirements file; import function without side effects.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Fresh venv runs tests; .env excluded, example only placeholders. Never commit credentials or assume imports from arbitrary working directory.

</details>

---

## Day 012 — Week 2 closed-book assessment

**Understand:** Assessment combines object design, fixture parsing and report output; make source replaceable.

**Trace this example:**

```text
Fixture: [{"server":"A","count":2},{"server":"A","count":3}]
```

**Your independent exercise:** Class-backed report generator: injected file source, grouping, CSV, corrupt input test, temporary paths.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

One row A,5 for summary contract; correct header, no global state, readable error and tests. Score with rubric.

</details>

---

## Day 013 — Logging and exceptions

**Understand:** Logging distinguishes DEBUG/INFO/WARNING/ERROR; exceptions signal failures. Catch specific errors at boundary.

**Trace this example:**

```text
import logging
logging.basicConfig(level=logging.INFO)
logging.info('processed=%s', 3)
```

**Your independent exercise:** Simulate success then invalid JSON; log run ID, count and error class, re-raise or return explicit status.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

No secrets in log; failure visible and nonzero CLI exit if required. Avoid catch-all pass or logging entire payload.

</details>

---

## Day 014 — Debugging and traceback

**Understand:** A traceback identifies failing stack frames; inspect the smallest failing input. References can alias mutable objects.

**Trace this example:**

```text
d={'A':{'total':1}}; g=d['A']; g['total']+=1
```

**Your independent exercise:** Predict mutation, reproduce result.get('total',0) bug, then make a regression test.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

d['A']['total']==2. Outer get returns 0; inner path needed. Reproduce with two rows from same group.

</details>

---

## Day 015 — Git and GitHub

**Understand:** Git stages changes, commits snapshots, branches isolate experiments. Diff before commit.

**Trace this example:**

```text
git status
git diff
git add reporting.py
git commit -m 'Fix aggregation grouping'
```

**Your independent exercise:** Create a practice branch, edit a test, inspect staged diff, merge. Resolve harmless text conflict.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

History contains meaningful commits; no untracked secrets; explain status vs diff vs log. Avoid force push to shared branch.

</details>

---

## Day 016 — Unit tests with pytest

**Understand:** Unit tests isolate behavior; fixtures supply deterministic data; mocks replace I/O. Assertions describe expected outputs.

**Trace this example:**

```text
def test_empty():
    assert aggregate([])=={}
```

**Your independent exercise:** Add normal, duplicate, empty, malformed and fresh-state tests. Inject a fake source that raises.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

At least five meaningful tests; failure reproduced before fix, pass after. Mock the boundary, not the logic being tested.

</details>

---

## Day 017 — DSA for automation

**Understand:** Choose algorithms by constraints. Set membership is average O(1), sorting O(n log n); deque handles FIFO efficiently.

**Trace this example:**

```text
from collections import deque
q=deque([1,2]); assert q.popleft()==1
```

**Your independent exercise:** Implement ordered dedupe, frequency counter and simple binary search on sorted list; explain complexity.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Expected O(n) dedupe/count, O(log n) binary search with sorted input. Avoid list.pop(0) for large FIFO queues.

</details>

---

## Day 018 — Week 3 closed-book assessment

**Understand:** Assessment: debugging starts with evidence, not random edits. Preserve behavior and document failure.

**Trace this example:**

```text
Bug: return summary inside loop.
```

**Your independent exercise:** Reproduce with two groups; add tests, fix, add logs and commit branch.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Both groups present; regression fails before and passes after fix. No secrets logged; describe root cause.

</details>

---

## Day 019 — Requirements and sample data

**Understand:** P1 requirement design: define schema and classification contract; 202 pending is distinct from failure.

**Trace this example:**

```text
{'server':'A','queueid':1,'status':202,'count':5}
```

**Your independent exercise:** Create 8 fixture rows covering 200,202,429,500, overlapping IDs and malformed record; write expected summary manually.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Explicit pending metric, grouping key, duplicate definition, missing data policy. Don't equate HTTP accepted with completed.

</details>

---

## Day 020 — Collector and aggregation

**Understand:** Collector fetches or reads data; pure aggregator transforms; use an interface for fakes.

**Trace this example:**

```text
def run(source): return aggregate(source())
```

**Your independent exercise:** Implement fake local collector and one-pass per-server/queue aggregation for P1 fixtures.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Totals reconcile with valid rows; unavailable server represented separately. Test empty and duplicate groups.

</details>

---

## Day 021 — Report and logging

**Understand:** Reports should be deterministic and timestamped; log summary using run ID; write atomically.

**Trace this example:**

```text
rows=sorted(summary.items()); logging.info('groups=%d',len(rows))
```

**Your independent exercise:** Generate JSON and CSV with stable headers, sample report and correlation ID.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Readable output, stable order, no sensitive payload, matching totals and complete file. Use ISO timestamps consistently.

</details>

---

## Day 022 — Scheduler and resilience

**Understand:** Schedulers trigger jobs independently of interactive shells. A lock avoids overlap; explicit paths avoid cwd issues.

**Trace this example:**

```text
# cron example: */10 * * * * /path/venv/bin/python /path/main.py
```

**Your independent exercise:** Configure a local dry-run scheduler and lock. Simulate second invocation and collector timeout.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Second run skipped or queued by documented policy; timeout bounded; no production execution. Remove test schedule afterward.

</details>

---

## Day 023 — Testing and README

**Understand:** A README is a reproducibility contract. Test failure paths, not only demo success.

**Trace this example:**

```text
python -m pytest -q
python main.py --help
```

**Your independent exercise:** Document setup, fixtures, run command, tests, architecture and limitations; verify from clean environment.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Commands actual and reproducible; failed-server scenario tested; .env.example sanitized; sample output consistent.

</details>

---

## Day 024 — Phase 1 milestone

**Understand:** Phase gate requires own implementation and explanation. Reading or copying example is not mastery.

**Trace this example:**

```text
Feature variant: add pending_count while preserving totals.
```

**Your independent exercise:** Demo P1, implement new metric independently, test and explain O(n)/O(k), lock and status policy.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

All mandatory P1 tests pass; score ≥80 and independent ≥14/20; if unmet, new variant and remediation. Record evidence.

</details>

---

