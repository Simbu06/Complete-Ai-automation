# Phase 5 — AI agents & advanced automation

Future daily detail is a proposed expansion of the recovered original sequence, not a transcript. Six core days per week, 120 minutes each; seventh day flexible recovery/rest. Daily allocation: 25m concepts + 30m guided implementation + 45m independent practice + 20m tests/explanation/notes. Assessment days: 15m read + 65m closed-book implementation + 25m tests + 15m explanation unless a mock specifies its own 120m allocation. Stop if gate not met; see [assessment policy](../assessments/README.md).

## Week 17: LangGraph foundations

Prerequisite: Phase 4 passed. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 097 — Workflow vs agent

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Compare fixed pipeline and adaptive tool choice; model graph nodes/edges, entry and terminal states.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 97: Workflow vs agent, prerequisite Phase 4 passed. Start with a diagnostic and simple example, then guide this task: Compare fixed pipeline and adaptive tool choice; model graph nodes/edges, entry and terminal states. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 098 — State and graph basics

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Create small LangGraph state schema, deterministic nodes and conditional edges for incident triage; use official docs for installed version.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 98: State and graph basics, prerequisite Day 97. Start with a diagnostic and simple example, then guide this task: Create small LangGraph state schema, deterministic nodes and conditional edges for incident triage; use official docs for installed version. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 099 — Routing

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Add classification node with validated route; handle unknown path, error state and loop limit.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 99: Routing, prerequisite Day 98. Start with a diagnostic and simple example, then guide this task: Add classification node with validated route; handle unknown path, error state and loop limit. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 100 — Checkpoint concept

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Persist synthetic run state using supported local checkpoint mechanism; resume after interruption without repeating completed work.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 100: Checkpoint concept, prerequisite Day 99. Start with a diagnostic and simple example, then guide this task: Persist synthetic run state using supported local checkpoint mechanism; resume after interruption without repeating completed work. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 101 — Independent graph exercise

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Build rule-based incident triage graph, then swap classifier with fake LLM; inspect trace and verify paths.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 101: Independent graph exercise, prerequisite Day 100. Start with a diagnostic and simple example, then guide this task: Build rule-based incident triage graph, then swap classifier with fake LLM; inspect trace and verify paths. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 102 — Week 17 assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Implement bounded graph with two routes and fallback; demonstrate resume or clearly simulate checkpoint, test each path.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 102: Week 17 assessment, prerequisite Day 101. Start with a diagnostic and simple example, then guide this task: Implement bounded graph with two routes and fallback; demonstrate resume or clearly simulate checkpoint, test each path. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 17 assessment answer / expected evidence (open after attempt)</summary>

Expected: state schema explicit, each route tested, unknown path safe, terminal state reachable, no infinite loop, checkpoint semantics explained.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **Workflow vs agent?** Workflow follows designed steps; agent selects actions dynamically within constraints.
2. **What is graph state?** Shared structured data passed/updated by nodes; design merge semantics carefully.
3. **How avoid infinite agent loops?** Hard step/time/token limits, terminal condition, validation and fallback.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 18: Agent tools and state

Prerequisite: Week 17 gate. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 103 — Tool design

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Define typed read-only get_queue_status/get_run_history tools with narrow arguments and fake data.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 103: Tool design, prerequisite Week 17 gate. Start with a diagnostic and simple example, then guide this task: Define typed read-only get_queue_status/get_run_history tools with narrow arguments and fake data. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 104 — Tool execution boundary

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Validate allowlist, input types and permissions in application; handle tool errors, timeouts and retry policy.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 104: Tool execution boundary, prerequisite Day 103. Start with a diagnostic and simple example, then guide this task: Validate allowlist, input types and permissions in application; handle tool errors, timeouts and retry policy. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 105 — State and memory

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Distinguish run state, checkpoint, conversation context and durable memory; keep sensitive data out of persistence.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 105: State and memory, prerequisite Day 104. Start with a diagnostic and simple example, then guide this task: Distinguish run state, checkpoint, conversation context and durable memory; keep sensitive data out of persistence. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 106 — Tool orchestration

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Build graph that chooses diagnostics and summarizes evidence; record tool call trace and bound concurrency/iterations.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 106: Tool orchestration, prerequisite Day 105. Start with a diagnostic and simple example, then guide this task: Build graph that chooses diagnostics and summarizes evidence; record tool call trace and bound concurrency/iterations. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 107 — Testing agents

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Mock model tool choices including hallucinated tool, invalid arguments and timeout; assert no unintended effects.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 107: Testing agents, prerequisite Day 106. Start with a diagnostic and simple example, then guide this task: Mock model tool choices including hallucinated tool, invalid arguments and timeout; assert no unintended effects. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 108 — Week 18 assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Create two-tool diagnosis agent with fake model and tests; prove unknown tool rejected, timeout stops safely.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 108: Week 18 assessment, prerequisite Day 107. Start with a diagnostic and simple example, then guide this task: Create two-tool diagnosis agent with fake model and tests; prove unknown tool rejected, timeout stops safely. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 18 assessment answer / expected evidence (open after attempt)</summary>

Expected: typed tools only, trace records request/outcome, no uncontrolled execution, state isolated by run ID, bounded calls, error route tested.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What is tool schema?** Contract for function name, description and argument types.
2. **Why separate memory from state?** State supports one run; durable memory persists across runs with privacy/lifecycle implications.
3. **Model proposes destructive command: what happens?** Application denies unallowlisted action; never interpret arbitrary generated text as executable code.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 19: Agentic workflows and MCP

Prerequisite: Week 18 gate. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 109 — Agentic orchestration

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Design diagnose -> retrieve -> plan -> approval -> act -> verify flow; identify where deterministic code is better.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 109: Agentic orchestration, prerequisite Week 18 gate. Start with a diagnostic and simple example, then guide this task: Design diagnose -> retrieve -> plan -> approval -> act -> verify flow; identify where deterministic code is better. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 110 — MCP concepts

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Explain Model Context Protocol host/client/server, tools/resources/prompts and transport concepts; use compatible local SDK/docs.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 110: MCP concepts, prerequisite Day 109. Start with a diagnostic and simple example, then guide this task: Explain Model Context Protocol host/client/server, tools/resources/prompts and transport concepts; use compatible local SDK/docs. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 111 — Local MCP server

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Expose read-only synthetic incident lookup tool, validate inputs and return structured evidence; no production credentials.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 111: Local MCP server, prerequisite Day 110. Start with a diagnostic and simple example, then guide this task: Expose read-only synthetic incident lookup tool, validate inputs and return structured evidence; no production credentials. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 112 — MCP client integration

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Connect approved local client to tool server, inspect capabilities and route permitted requests; mock server failure.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 112: MCP client integration, prerequisite Day 111. Start with a diagnostic and simple example, then guide this task: Connect approved local client to tool server, inspect capabilities and route permitted requests; mock server failure. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 113 — Multi-step workflow

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Combine agent graph, retrieval and read-only MCP diagnostic; record source and state, test unavailable tool fallback.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 113: Multi-step workflow, prerequisite Day 112. Start with a diagnostic and simple example, then guide this task: Combine agent graph, retrieval and read-only MCP diagnostic; record source and state, test unavailable tool fallback. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 114 — Week 19 assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Demonstrate one local read-only MCP tool and agent integration; test invalid args/unavailable server, explain trust boundary.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 114: Week 19 assessment, prerequisite Day 113. Start with a diagnostic and simple example, then guide this task: Demonstrate one local read-only MCP tool and agent integration; test invalid args/unavailable server, explain trust boundary. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 19 assessment answer / expected evidence (open after attempt)</summary>

Expected: tool discovery and execution work locally or documented mock transport, typed arguments validated, no remote writes, failure route safe; client/server distinction clear.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What is MCP?** Standard protocol for connecting AI applications to tools, resources and prompts through servers.
2. **Is MCP an agent framework?** No; it standardizes integration, while agent orchestration handles decisions and state.
3. **How trust a tool server?** Verify provenance, restrict permissions/network, validate results and arguments, isolate secrets and review write operations.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 20: Human approval, security and guardrails

Prerequisite: Weeks 17–19 gates. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 115 — Approval workflow

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Define explicit approve/reject/expire state; bind approval to exact action arguments, identity and version.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 115: Approval workflow, prerequisite Weeks 17–19 gates. Start with a diagnostic and simple example, then guide this task: Define explicit approve/reject/expire state; bind approval to exact action arguments, identity and version. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 116 — Least privilege and secret handling

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Design read-only vs write tool credentials, env/secret store, redacted logs, deny-by-default.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 116: Least privilege and secret handling, prerequisite Day 115. Start with a diagnostic and simple example, then guide this task: Design read-only vs write tool credentials, env/secret store, redacted logs, deny-by-default. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 117 — Prompt injection and unsafe inputs

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Test malicious ticket/doc/tool text; treat as untrusted, enforce authorization outside model and allowlist destinations.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 117: Prompt injection and unsafe inputs, prerequisite Day 116. Start with a diagnostic and simple example, then guide this task: Test malicious ticket/doc/tool text; treat as untrusted, enforce authorization outside model and allowlist destinations. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 118 — Idempotency and audit trail

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Use durable action ID, dedupe on replay, store decision and outcome, verify side effect or mark uncertain.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 118: Idempotency and audit trail, prerequisite Day 117. Start with a diagnostic and simple example, then guide this task: Use durable action ID, dedupe on replay, store decision and outcome, verify side effect or mark uncertain. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 119 — Agent safety exercise

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Build simulated remediation approval gate; reject, expire, replay and argument-change tests; dry-run default.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 119: Agent safety exercise, prerequisite Day 118. Start with a diagnostic and simple example, then guide this task: Build simulated remediation approval gate; reject, expire, replay and argument-change tests; dry-run default. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 120 — Phase 5 milestone

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Demo safe graph with read-only diagnostics and approved mock action; pass threat scenarios and explain recovery.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 120: Phase 5 milestone, prerequisite Day 119. Start with a diagnostic and simple example, then guide this task: Demo safe graph with read-only diagnostics and approved mock action; pass threat scenarios and explain recovery. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 20 assessment answer / expected evidence (open after attempt)</summary>

Expected: no action before matching unexpired approval, duplicate action ID no extra effect, changed arguments invalidate approval, untrusted instructions ignored, audit evidence exists.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **Why human-in-the-loop?** High-impact actions require independent authorization and review, not model confidence.
2. **What is least privilege?** Give each actor only permissions necessary for its task.
3. **How handle crash after action?** Persist action identity, reconcile actual side effect before retry; approval and idempotency guard repeat execution.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

