# Phase 1 — Python & software foundations

Status: future daily detail is a proposed expansion of the recovered original sequence, not a transcript. Day 1 and Day 2 titles and Day 1.1 are historical. Six core days per week, 120 minutes each (312 hours total across all phases). Use buffer day for recovery/rest. The extra historical Day 1.1 is not a numbered core day. Each day's time: 25m concepts + 30m guided implementation + 45m independent practice + 20m tests/explanation/notes. On assessment days: 15m read + 65m closed-book implementation + 25m tests + 15m explanation. Stop if gate not met; see [assessment policy](../assessments/README.md).

## Week 1: Python and independent coding

Prerequisite: None; Day 1.1 clears the Day 1 gate. Use official documentation and synthetic data. Record output in progress tracker.

### Day 001 — Python collections, loops, hashing

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Deduplicate queue IDs in order, count statuses, group totals and occurrences; explain O(n) expected time and nested keys.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 1: Python collections, loops, hashing, prerequisite None; Day 1.1 clears the Day 1 gate. Start with a diagnostic and simple example, then guide this task: Deduplicate queue IDs in order, count statuses, group totals and occurrences; explain O(n) expected time and nested keys. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 002 — Functions and modular programming

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Write separate extract, aggregate and report functions; use parameters, returns, scope, default arguments, mutable-default avoidance and __main__ guard.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 2: Functions and modular programming, prerequisite Day 1. Start with a diagnostic and simple example, then guide this task: Write separate extract, aggregate and report functions; use parameters, returns, scope, default arguments, mutable-default avoidance and __main__ guard. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 003 — Conditionals, iteration and comprehensions

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Filter synthetic failed queue rows and build normalized records with list/dict comprehensions; compare readable loop.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 3: Conditionals, iteration and comprehensions, prerequisite Day 2. Start with a diagnostic and simple example, then guide this task: Filter synthetic failed queue rows and build normalized records with list/dict comprehensions; compare readable loop. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 004 — Errors and input validation

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Raise meaningful ValueError for malformed counts; handle missing optional keys, nulls and type errors without swallowing failures.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 4: Errors and input validation, prerequisite Day 3. Start with a diagnostic and simple example, then guide this task: Raise meaningful ValueError for malformed counts; handle missing optional keys, nulls and type errors without swallowing failures. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 005 — Independent operational exercise

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Given multiple servers and queue IDs, build a summary with success rate and duplicate counts, test empty and repeated records, explain tradeoffs.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 5: Independent operational exercise, prerequisite Day 4. Start with a diagnostic and simple example, then guide this task: Given multiple servers and queue IDs, build a summary with success rate and duplicate counts, test empty and repeated records, explain tradeoffs. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 006 — Week 1 closed-book assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Implement aggregate(records) with a composite server/queue key; test two servers sharing an ID, empty input and malformed records. Explain hashing and mutable defaults.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 6: Week 1 closed-book assessment, prerequisite Day 5. Start with a diagnostic and simple example, then guide this task: Implement aggregate(records) with a composite server/queue key; test two servers sharing an ID, empty input and malformed records. Explain hashing and mutable defaults. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 1 assessment answer / expected evidence (open after attempt)</summary>

Expected: one group per (server, queueid), totals sum correctly, malformed required data raises; set/dict lookups average O(1); use None then create a fresh list instead of a mutable default.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What is a hashable key?** A value with stable hash/equality, e.g. string or tuple of hashables; lists are not hashable.
2. **Why use pure functions?** Explicit inputs/outputs enable isolated testing; keep I/O separate.
3. **How do you aggregate 1M rows?** Stream records in one pass, group by key; O(n) expected time and O(k) memory; consider database aggregation if k is large.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 2: OOP, modularity, JSON/CSV and files

Prerequisite: Week 1 gate. Use official documentation and synthetic data. Record output in progress tracker.

### Day 007 — Classes and objects

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Create ServerConfig class with constructor, attributes and instance methods; compare to dict.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 7: Classes and objects, prerequisite Week 1 gate. Start with a diagnostic and simple example, then guide this task: Create ServerConfig class with constructor, attributes and instance methods; compare to dict. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 008 — Composition and encapsulation

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Build Monitor using injected client and reporter; prefer composition over unnecessary inheritance.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 8: Composition and encapsulation, prerequisite Day 7. Start with a diagnostic and simple example, then guide this task: Build Monitor using injected client and reporter; prefer composition over unnecessary inheritance. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 009 — JSON and CSV

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Parse nested JSON with json.loads; serialize summary and CSV with headers; handle encoding and required fields.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 9: JSON and CSV, prerequisite Day 8. Start with a diagnostic and simple example, then guide this task: Parse nested JSON with json.loads; serialize summary and CSV with headers; handle encoding and required fields. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 010 — Files and paths

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Use pathlib, with open, temporary directory, atomic replace; test missing and corrupt files.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 10: Files and paths, prerequisite Day 9. Start with a diagnostic and simple example, then guide this task: Use pathlib, with open, temporary directory, atomic replace; test missing and corrupt files. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 011 — Package structure and configuration

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Separate src, tests, config, .env.example; load env settings, never commit secrets; create venv and requirements.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 11: Package structure and configuration, prerequisite Day 10. Start with a diagnostic and simple example, then guide this task: Separate src, tests, config, .env.example; load env settings, never commit secrets; create venv and requirements. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 012 — Week 2 closed-book assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Build a class-backed file reporter with injected data source; read JSON, validate rows, write CSV, handle invalid input and test with temporary files.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 12: Week 2 closed-book assessment, prerequisite Day 11. Start with a diagnostic and simple example, then guide this task: Build a class-backed file reporter with injected data source; read JSON, validate rows, write CSV, handle invalid input and test with temporary files. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 2 assessment answer / expected evidence (open after attempt)</summary>

Expected: correct headers, one summary per group, context-managed file handles, no global mutable state, injected fake source, clear error for corrupt JSON.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What is self?** The instance passed to an instance method.
2. **When prefer composition?** When behavior varies by dependency, inject it rather than force a class hierarchy.
3. **How avoid partial report files?** Write to temporary file on the same filesystem, validate then replace atomically; handle failure and cleanup.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 3: Logging, debugging, Git, testing and DSA

Prerequisite: Week 2 gate. Use official documentation and synthetic data. Record output in progress tracker.

### Day 013 — Logging and exceptions

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Configure Python logging with levels/timestamps; log summary not secrets; demonstrate try/except/finally and re-raise.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 13: Logging and exceptions, prerequisite Week 2 gate. Start with a diagnostic and simple example, then guide this task: Configure Python logging with levels/timestamps; log summary not secrets; demonstrate try/except/finally and re-raise. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 014 — Debugging and traceback

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Reproduce wrong-level dict bug and mutable aliasing; use debugger/breakpoints and smallest failing input.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 14: Debugging and traceback, prerequisite Day 13. Start with a diagnostic and simple example, then guide this task: Reproduce wrong-level dict bug and mutable aliasing; use debugger/breakpoints and smallest failing input. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 015 — Git and GitHub

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Practice git status, add, commit, branch, merge, diff, .gitignore; resolve a harmless conflict in practice repo.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 15: Git and GitHub, prerequisite Day 14. Start with a diagnostic and simple example, then guide this task: Practice git status, add, commit, branch, merge, diff, .gitignore; resolve a harmless conflict in practice repo. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 016 — Unit tests with pytest

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Write parametrized tests, fixtures, assert and mock network dependency; distinguish unit/integration tests.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 16: Unit tests with pytest, prerequisite Day 15. Start with a diagnostic and simple example, then guide this task: Write parametrized tests, fixtures, assert and mock network dependency; distinguish unit/integration tests. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 017 — DSA for automation

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Solve order-preserving dedupe, frequency counts, sorting and simple search; explain big-O and space, practice stack/queue.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 17: DSA for automation, prerequisite Day 16. Start with a diagnostic and simple example, then guide this task: Solve order-preserving dedupe, frequency counts, sorting and simple search; explain big-O and space, practice stack/queue. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 018 — Week 3 closed-book assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Debug a deliberately incorrect aggregation, write five tests, add structured logs and commit fix on a branch.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 18: Week 3 closed-book assessment, prerequisite Day 17. Start with a diagnostic and simple example, then guide this task: Debug a deliberately incorrect aggregation, write five tests, add structured logs and commit fix on a branch. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 3 assessment answer / expected evidence (open after attempt)</summary>

Expected: regression test fails before fix and passes after, no secret in logs, correct grouping, meaningful commit; sorting O(n log n), set-based dedupe O(n) expected.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What is unit testing?** Test a small isolated behavior with deterministic input.
2. **Why avoid catching Exception everywhere?** It hides unexpected bugs; catch specific errors and propagate or log intentionally.
3. **How investigate intermittent failures?** Correlation IDs, timestamps, reproducible fixtures, compare successful/failed traces and mock dependency failures.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 4: Multi-server monitoring and reporting project

Prerequisite: Weeks 1–3 gates. Use official documentation and synthetic data. Record output in progress tracker.

### Day 019 — Requirements and sample data

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Define per-server counts, latency and error classes; use synthetic fixtures and project P1 acceptance tests.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 19: Requirements and sample data, prerequisite Weeks 1–3 gates. Start with a diagnostic and simple example, then guide this task: Define per-server counts, latency and error classes; use synthetic fixtures and project P1 acceptance tests. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 020 — Collector and aggregation

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Implement pluggable local/mock collector, validate schema and summarize by server/queue.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 20: Collector and aggregation, prerequisite Day 19. Start with a diagnostic and simple example, then guide this task: Implement pluggable local/mock collector, validate schema and summarize by server/queue. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 021 — Report and logging

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Generate CSV/JSON, human-readable summary, timestamp and correlation ID; use safe log levels.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 21: Report and logging, prerequisite Day 20. Start with a diagnostic and simple example, then guide this task: Generate CSV/JSON, human-readable summary, timestamp and correlation ID; use safe log levels. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 022 — Scheduler and resilience

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Run CLI locally; add cron or systemd timer with overlap prevention, timeout and exit code; simulate missing server.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 22: Scheduler and resilience, prerequisite Day 21. Start with a diagnostic and simple example, then guide this task: Run CLI locally; add cron or systemd timer with overlap prevention, timeout and exit code; simulate missing server. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 023 — Testing and README

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Unit/integration tests, .env.example, setup command, architecture, sample report and limitations.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 23: Testing and README, prerequisite Day 22. Start with a diagnostic and simple example, then guide this task: Unit/integration tests, .env.example, setup command, architecture, sample report and limitations. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 024 — Phase 1 milestone

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Demo P1 without AI assistance; implement a new metric in 30 minutes, explain code and demonstrate failure handling.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 24: Phase 1 milestone, prerequisite Day 23. Start with a diagnostic and simple example, then guide this task: Demo P1 without AI assistance; implement a new metric in 30 minutes, explain code and demonstrate failure handling. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 4 assessment answer / expected evidence (open after attempt)</summary>

Expected: all P1 mandatory tests pass, totals reconcile, failed server reported separately, scheduler dry-run, explain code independently; phase rubric in assessments.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What is a cron expression?** Five fields minute/hour/day/month/weekday describing when a command runs.
2. **Why separate collector and aggregator?** Changing source or output does not require rewriting business logic; test with fakes.
3. **How prevent overlapping scheduled executions?** Single-instance lock or scheduler concurrency setting plus bounded timeout and recovery.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

