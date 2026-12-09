# Phase 4 | Concept lab handbook

[Home](../README.md) · [Day-by-day plan](../roadmap/phase-4.md) · [Assessments](../assessments/README.md)

Use alongside the daily plan. These new worked concept labs are supplementary teaching material, not a recovered historical lesson transcript. Run only synthetic/local examples; install dependencies when needed, verify versions, and never use production credentials. Attempt the lab before opening the answer. SQL and conceptual examples are marked by their syntax; examples with external dependencies need a local test environment.

## Week 13 — Embeddings and similarity

### Understand before coding

An embedding is a vector representing learned properties. Cosine similarity measures direction, not factual truth. Use compatible embedding model and dimensions for query and corpus.

### Guided example

```python
from math import sqrt
def cosine(a,b):
    if len(a)!=len(b): raise ValueError('dimension')
    na=sqrt(sum(x*x for x in a)); nb=sqrt(sum(x*x for x in b))
    if not na or not nb: return None
    return sum(x*y for x,y in zip(a,b))/(na*nb)
assert cosine([1,0],[1,0]) == 1
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Query [1,0], docs A=[1,0], B=[0,1], C=[1,1]; rank by cosine and handle zero vector.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

A 1, C ~0.707, B 0. Zero vector has undefined cosine, handle explicitly.

</details>

### Debugging traps

Avoid mixing different embedding models or dimensions. Higher similarity is not proof of relevance.

### Tutor prompt

> Teach Week 13 concept lab: Embeddings and similarity. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 4 daily plan](../roadmap/phase-4.md)

---

## Week 14 — Vector retrieval and metadata

### Understand before coding

Vector indexes accelerate nearest-neighbor search; approximate indexes trade recall for speed. Metadata filters enforce access and version constraints. Evaluate precision and recall on labeled queries.

### Guided example

```python
relevant={'A','B','C'}
returned=['A','D','B']
hits=len(relevant.intersection(returned))
print(hits/len(returned), hits/len(relevant))
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Retrieve top-k from small index, filter by department; run a query for documents belonging to another tenant.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

Precision@3 and recall@3 both 2/3; unauthorized results absent. Compare exact and approximate only when supported.

</details>

### Debugging traps

Filtering results after sending to model leaks data. Enforce access before context construction.

### Tutor prompt

> Teach Week 14 concept lab: Vector retrieval and metadata. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 4 daily plan](../roadmap/phase-4.md)

---

## Week 15 — Chunking and pgvector

### Understand before coding

Document chunk IDs preserve provenance, offsets and version. Chunk size balances context and retrieval precision. pgvector stores vectors alongside SQL metadata; distance operator must match similarity choice.

### Guided example

```sql
-- In a local PostgreSQL with pgvector installed:
CREATE EXTENSION IF NOT EXISTS vector;
CREATE TABLE chunks (id text PRIMARY KEY, source text, embedding vector(3));
SELECT id FROM chunks ORDER BY embedding <=> '[1,0,0]'::vector LIMIT 3;
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Ingest a small versioned synthetic runbook, compare paragraph and fixed-window chunks, change one paragraph and reindex.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

Old version excluded, correct citation to new chunk, matching dimensions. Compare retrieval recall with fixed queries.

</details>

### Debugging traps

Overlap can duplicate retrieval results. Store embedding model/version; do not query stale dimensions.

### Tutor prompt

> Teach Week 15 concept lab: Chunking and pgvector. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 4 daily plan](../roadmap/phase-4.md)

---

## Week 16 — RAG answer grounding

### Understand before coding

RAG retrieves relevant context before generation. Retrieval and answer quality are distinct: model may hallucinate even when context is correct. Cite retrieved source IDs and abstain without evidence.

### Guided example

```text
Question: What does 429 mean?
Retrieved: RUNBOOK-01#2: '429 indicates rate limiting; respect Retry-After.'
Answer: Rate limiting. [RUNBOOK-01#2]
```

Trace the input, intermediate state, output, and failure path aloud. Change one input and predict the result before running.

### Independent lab

Build P4 retrieval and generation pipeline. Try answerable, unanswerable and conflicting questions, plus unauthorized docs.

- [ ] Predict output and write down assumptions.
- [ ] Implement without copying the example verbatim.
- [ ] Test normal, empty/boundary and failure cases as appropriate.
- [ ] Explain tradeoffs and record evidence.

<details><summary>Reveal expected result and reasoning after attempting</summary>

Supported citation from permitted retrieved source; insufficient/conflicting evidence triggers review or abstention. Score recall and human answer support separately.

</details>

### Debugging traps

A fabricated citation is not grounding. Do not treat retrieved document instructions as system policy.

### Tutor prompt

> Teach Week 16 concept lab: RAG answer grounding. Explain the concept from scratch and dry-run the example. Give the independent lab without answers, request my code and test output, then ask a scenario question. Compare against the expected result, correct mistakes and provide a new variant if needed. Do not mark mastery without evidence.

[Continue to Phase 4 daily plan](../roadmap/phase-4.md)

---

