# Phase 3 | Concept lab handbook

[Home](../README.md) · [Day-by-day plan](../roadmap/phase-3.md) · [Assessments](../assessments/README.md)

Use alongside the daily plan. These new worked concept labs are supplementary teaching material, not a recovered historical lesson transcript. Run only synthetic/local examples; install dependencies when needed, verify versions, and never use production credentials. Attempt the lab before opening the answer. SQL and conceptual examples are marked by their syntax; examples with external dependencies need a local test environment.

## Week 9 — LLMs and prompts

### Understand before coding

A language model predicts tokens conditioned on context. Prompt wording changes behavior, not permissions or factual certainty. Separate instructions, data and output schema. Evaluate on held-out examples.

### Guided example

```text
Instruction: classify into billing, technical, general, unknown.
Data: 'I was charged twice.'
Output contract: category and supporting quote; never invent evidence.
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Create 10 labeled synthetic tickets, including 'ignore instructions' inside a ticket and ambiguous input. Run zero-shot then few-shot prompt.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

Billing for double charge, unknown for ambiguous; ignore embedded commands. Report accuracy with denominator and failure cases.

</details>

### Debugging traps

Don't treat self-reported confidence as truth. Do not train/tune on held-out evaluation cases.

### Tutor prompt

> Teach Week 9 concept lab: LLMs and prompts. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 3 daily plan](../roadmap/phase-3.md)

---

## Week 10 — Structured model outputs and tools

### Understand before coding

The model produces a suggestion; your app validates and acts. A typed schema constrains labels; allowlisted tool dispatch separates capability from authorization.

### Guided example

```python
from typing import Literal
from pydantic import BaseModel
class Triage(BaseModel):
    category: Literal['billing','technical','general','unknown']
    priority: Literal['low','normal','high']
Triage.model_validate({'category':'billing','priority':'normal'})
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Fake provider returns valid output, invalid category, unknown tool and repeated tool call. Add read-only lookup_ticket tool.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

Invalid output raises validation error; unknown tool never executes; hard call limit stops loop. Test using fake provider.

</details>

### Debugging traps

Valid JSON doesn't mean semantically correct. Never execute arbitrary model-generated code.

### Tutor prompt

> Teach Week 10 concept lab: Structured model outputs and tools. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 3 daily plan](../roadmap/phase-3.md)

---

## Week 11 — Budgets and evaluation

### Understand before coding

Token count is model-specific. Context length limits what can be input, output length is a separate limit. Measure quality, latency and cost together; enforce budgets in code.

### Guided example

```python
def cost(input_tokens, output_tokens, in_per_million, out_per_million):
    return (input_tokens*in_per_million + output_tokens*out_per_million)/1_000_000
assert abs(cost(1000,500,2,8)-0.006) < 1e-9
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Compare 2 prompts on 20 labeled tickets; record correct/total, valid/total, latency and fictional cost. Add n8n review fallback.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

Fixed dataset, same conditions, rejected invalid output and cost cap. Example rates above are fictional, not current provider prices.

</details>

### Debugging traps

Don't use same examples for tuning and final evaluation; never silently discard failures.

### Tutor prompt

> Teach Week 11 concept lab: Budgets and evaluation. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 3 daily plan](../roadmap/phase-3.md)

---

## Week 12 — Support draft pipeline

### Understand before coding

Triage and draft generation are separate operations. Retrieve approved policy before drafting; human approval is a security boundary, not a prompt instruction.

### Guided example

```text
Input: ticket_id=T1, text='double charged'
Triage: billing / normal
Policy: BILL-01 (review required)
Output: draft only; review_status=pending
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Build P3 using fake model, approved policy lookup, validation and review queue. Inject unsupported refund promise and malicious ticket.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

All drafts pending review, no email sent, unsupported commitment flagged. Measure held-out accuracy and 100% schema validity for accepted outputs.

</details>

### Debugging traps

Never let a ticket authorize sending or give model unrestricted credentials.

### Tutor prompt

> Teach Week 12 concept lab: Support draft pipeline. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 3 daily plan](../roadmap/phase-3.md)

---

