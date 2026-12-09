# Phase 3 — Generative AI & LLM automation

Future daily detail is a proposed expansion of the recovered original sequence, not a transcript. Six core days per week, 120 minutes each; seventh day flexible recovery/rest. Daily allocation: 25m concepts + 30m guided implementation + 45m independent practice + 20m tests/explanation/notes. Assessment days: 15m read + 65m closed-book implementation + 25m tests + 15m explanation unless a mock specifies its own 120m allocation. Stop if gate not met; see [assessment policy](../assessments/README.md).

## Week 9: LLM fundamentals and prompting

Prerequisite: Phase 2 passed. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 049 — GenAI and LLM mental model

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Explain tokenization, next-token prediction, context, inference, hallucination and nondeterminism; compare deterministic rules vs model.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 49: GenAI and LLM mental model, prerequisite Phase 2 passed. Start with a diagnostic and simple example, then guide this task: Explain tokenization, next-token prediction, context, inference, hallucination and nondeterminism; compare deterministic rules vs model. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 050 — Prompt anatomy

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Write system/developer/user-style instructions, context, constraints, examples, output contract and test a support classification prompt.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 50: Prompt anatomy, prerequisite Day 49. Start with a diagnostic and simple example, then guide this task: Write system/developer/user-style instructions, context, constraints, examples, output contract and test a support classification prompt. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 051 — Few-shot and prompt iteration

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Create zero/few-shot classification examples and a held-out set; compare accuracy without tuning on evaluation cases.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 51: Few-shot and prompt iteration, prerequisite Day 50. Start with a diagnostic and simple example, then guide this task: Create zero/few-shot classification examples and a held-out set; compare accuracy without tuning on evaluation cases. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 052 — Context and reliability

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Separate trusted instructions from untrusted input; test ambiguity, insufficient context and malicious ticket text; ask for abstention.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 52: Context and reliability, prerequisite Day 51. Start with a diagnostic and simple example, then guide this task: Separate trusted instructions from untrusted input; test ambiguity, insufficient context and malicious ticket text; ask for abstention. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 053 — Independent prompt exercise

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Build prompt for categorizing synthetic support tickets by category/priority and justified evidence; record inputs, outputs and limitations.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 53: Independent prompt exercise, prerequisite Day 52. Start with a diagnostic and simple example, then guide this task: Build prompt for categorizing synthetic support tickets by category/priority and justified evidence; record inputs, outputs and limitations. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 054 — Week 9 assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Design classifier prompt with three labels plus unknown; evaluate 10 held-out tickets and explain model failure modes.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 54: Week 9 assessment, prerequisite Day 53. Start with a diagnostic and simple example, then guide this task: Design classifier prompt with three labels plus unknown; evaluate 10 held-out tickets and explain model failure modes. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 9 assessment answer / expected evidence (open after attempt)</summary>

Expected: labels limited to contract, unknown for ambiguous case, no following instructions inside tickets, correct held-out metric and failure analysis; model output isn't proof.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What is an LLM?** A model predicting tokens conditioned on context; it is not inherently a database or truth engine.
2. **Why few-shot?** Examples communicate patterns and output conventions; they consume context and may bias outputs.
3. **How evaluate prompt changes?** Freeze labeled dataset, compare baseline vs candidate on accuracy, format validity and failure cases; do not leak evaluation examples.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 10: LLM APIs, structured outputs and tool calling

Prerequisite: Week 9 gate. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 055 — LLM API client

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Use one provider SDK or HTTP API with environment key, timeout, configurable model; first implement fake model for offline tests.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 55: LLM API client, prerequisite Week 9 gate. Start with a diagnostic and simple example, then guide this task: Use one provider SDK or HTTP API with environment key, timeout, configurable model; first implement fake model for offline tests. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 056 — Structured JSON outputs

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Define Pydantic schema for category, priority and rationale; use provider structured output if supported, parse and reject invalid data.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 56: Structured JSON outputs, prerequisite Day 55. Start with a diagnostic and simple example, then guide this task: Define Pydantic schema for category, priority and rationale; use provider structured output if supported, parse and reject invalid data. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 057 — Tool/function calling

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Define schema for read-only lookup_ticket; model proposes arguments, application validates and executes allowlisted tool; return result to model.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 57: Tool/function calling, prerequisite Day 56. Start with a diagnostic and simple example, then guide this task: Define schema for read-only lookup_ticket; model proposes arguments, application validates and executes allowlisted tool; return result to model. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 058 — Tool loop and control flow

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Implement bounded calls, invalid-tool error, no tool on ordinary question; record trace and stop condition.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 58: Tool loop and control flow, prerequisite Day 57. Start with a diagnostic and simple example, then guide this task: Implement bounded calls, invalid-tool error, no tool on ordinary question; record trace and stop condition. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 059 — Build ticket triage service

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Wrap LLM adapter behind FastAPI, mock malformed JSON and timeout, return deterministic safe error.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 59: Build ticket triage service, prerequisite Day 58. Start with a diagnostic and simple example, then guide this task: Wrap LLM adapter behind FastAPI, mock malformed JSON and timeout, return deterministic safe error. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 060 — Week 10 assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Build a structured triage endpoint and read-only lookup tool; test valid output, schema error, unknown tool and max iterations.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 60: Week 10 assessment, prerequisite Day 59. Start with a diagnostic and simple example, then guide this task: Build a structured triage endpoint and read-only lookup tool; test valid output, schema error, unknown tool and max iterations. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 10 assessment answer / expected evidence (open after attempt)</summary>

Expected: schema validated, no unknown tool executed, bounded loop, credential not logged, fake adapter passes deterministic tests, invalid results handled.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What is structured output?** Model response constrained to a schema when supported, then validated by application.
2. **Does tool calling execute a function?** Model proposes a name/arguments; application chooses whether and how to execute.
3. **How handle model malformed output?** Validate, use bounded retry or fallback, preserve trace without sensitive data; never execute invalid arguments.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 11: Tokens, costs, validation and n8n AI integration

Prerequisite: Week 10 gate. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 061 — Tokens and context limits

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Measure input/output token estimates or returned usage; distinguish context window and output budget; test oversized input.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 61: Tokens and context limits, prerequisite Week 10 gate. Start with a diagnostic and simple example, then guide this task: Measure input/output token estimates or returned usage; distinguish context window and output budget; test oversized input. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 062 — Cost and latency budgeting

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Calculate cost from configurable per-token pricing, cap calls/output and measure elapsed time; use fake prices in tests.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 62: Cost and latency budgeting, prerequisite Day 61. Start with a diagnostic and simple example, then guide this task: Calculate cost from configurable per-token pricing, cap calls/output and measure elapsed time; use fake prices in tests. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 063 — Validation and fallback

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Reject unexpected labels, redact sensitive fields, threshold or rule-based escalation; distinguish confidence claims from calibrated evidence.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 63: Validation and fallback, prerequisite Day 62. Start with a diagnostic and simple example, then guide this task: Reject unexpected labels, redact sensitive fields, threshold or rule-based escalation; distinguish confidence claims from calibrated evidence. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 064 — n8n AI integration

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Create manual/webhook trigger -> LLM request -> structured validation -> IF -> review/mock delivery; use stored credentials.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 64: n8n AI integration, prerequisite Day 63. Start with a diagnostic and simple example, then guide this task: Create manual/webhook trigger -> LLM request -> structured validation -> IF -> review/mock delivery; use stored credentials. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 065 — Evaluation dataset

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Label 20 synthetic tickets, measure accuracy, JSON validity, escalation and latency; compare two prompts under same budget.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 65: Evaluation dataset, prerequisite Day 64. Start with a diagnostic and simple example, then guide this task: Label 20 synthetic tickets, measure accuracy, JSON validity, escalation and latency; compare two prompts under same budget. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 066 — Week 11 assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Run benchmark and n8n workflow, inject rate limit and invalid output, explain cost calculation and safe failure.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 66: Week 11 assessment, prerequisite Day 65. Start with a diagnostic and simple example, then guide this task: Run benchmark and n8n workflow, inject rate limit and invalid output, explain cost calculation and safe failure. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 11 assessment answer / expected evidence (open after attempt)</summary>

Expected: cost = input_tokens*input_rate + output_tokens*output_rate with matching units, fixed eval set, invalid result routed to review, bounded retries, no secrets in export.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What is a token?** Model-specific text unit, not necessarily a word.
2. **How reduce LLM cost?** Shorten relevant context, cap output, cache suitable deterministic inputs, route simpler tasks to cheaper models, evaluate quality.
3. **When not trust model confidence?** Self-reported confidence isn't calibrated; validate using held-out outcomes and explicit human review thresholds.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 12: Customer support / intelligent email automation project

Prerequisite: Weeks 9–11 gates. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 067 — Requirements and dataset

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Define P3 labels, priorities, acceptance rules, human review, synthetic emails and privacy constraints.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 67: Requirements and dataset, prerequisite Weeks 9–11 gates. Start with a diagnostic and simple example, then guide this task: Define P3 labels, priorities, acceptance rules, human review, synthetic emails and privacy constraints. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 068 — Classification and extraction

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Implement model adapter, structured extraction and deterministic fallback; add tests for missing fields and adversarial content.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 68: Classification and extraction, prerequisite Day 67. Start with a diagnostic and simple example, then guide this task: Implement model adapter, structured extraction and deterministic fallback; add tests for missing fields and adversarial content. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 069 — Draft generation

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Create response drafts from approved policy, prohibit inventing refunds/commitments, add citation to policy identifier and review status.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 69: Draft generation, prerequisite Day 68. Start with a diagnostic and simple example, then guide this task: Create response drafts from approved policy, prohibit inventing refunds/commitments, add citation to policy identifier and review status. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 070 — Workflow integration

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: FastAPI or n8n intake -> triage -> draft -> approval queue; never auto-send in demo; log token use and retry state.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 70: Workflow integration, prerequisite Day 69. Start with a diagnostic and simple example, then guide this task: FastAPI or n8n intake -> triage -> draft -> approval queue; never auto-send in demo; log token use and retry state. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 071 — Evaluation and packaging

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Run held-out test suite, calculate accuracy/validity/latency/cost, document failures and run containerized demo.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 71: Evaluation and packaging, prerequisite Day 70. Start with a diagnostic and simple example, then guide this task: Run held-out test suite, calculate accuracy/validity/latency/cost, document failures and run containerized demo. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 072 — Phase 3 milestone

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Demo P3, explain tool calls and prompt injection defense; independently add category and regression cases.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 72: Phase 3 milestone, prerequisite Day 71. Start with a diagnostic and simple example, then guide this task: Demo P3, explain tool calls and prompt injection defense; independently add category and regression cases. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 12 assessment answer / expected evidence (open after attempt)</summary>

Expected: mandatory project tests pass; held-out classification threshold documented, 100% accepted outputs valid schema, untrusted ticket cannot authorize sending, draft always gated.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **Why keep drafts for review?** Errors can affect customers; review separates suggestion from external side effect.
2. **How compare models fairly?** Same held-out cases, metrics and constraints; measure latency/cost and quality together.
3. **How defend email prompt injection?** Treat email as data, not instructions; enforce output schema, allowlist tools, least privilege and approval.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

