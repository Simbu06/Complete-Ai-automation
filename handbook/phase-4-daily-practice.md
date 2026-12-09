# Phase 4 — Day-by-day guided practice

[Home](../README.md) · [Roadmap](../roadmap/phase-4.md) · [Concept labs](phase-4-labs.md)

New study cards, not completed sessions. Examples are illustrative; use synthetic local data. Attempt before revealing answers.

## Day 073 — Embedding intuition

**Understand:** Embeddings map content to dense numeric vectors where related meanings may be close. Similarity is empirical, not proof of truth.

**Trace this example:**

```text
'reset password' and 'cannot sign in' may be closer than 'invoice payment'.
```

**Your independent exercise:** Choose 8 synthetic short texts and predict nearest neighbors before embedding with a local/mock or configured model.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Compare predictions with returned rankings; record model/dimension. A semantic match can still be factually wrong.

</details>

---

## Day 074 — Vector math essentials

**Understand:** Cosine compares angle, dot product also depends on magnitude unless normalized; Euclidean is distance.

**Trace this example:**

```text
a=[1,0], b=[1,1]; cos(a,b)=1/sqrt(2)
```

**Your independent exercise:** Implement cosine and Euclidean distance for [1,0],[1,1],[0,1]; handle zero vector.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

cos=0.7071 and 0 for orthogonal; distance 1 and sqrt(2); zero norm policy explicit.

</details>

---

## Day 075 — Embedding API and batching

**Understand:** Embedding clients batch requests, preserve input-to-vector mapping and model identity.

**Trace this example:**

```text
docs=['a','b','c']; vectors=embed(docs)
```

**Your independent exercise:** Mock 3 texts with batch size 2; inject failure and response length mismatch.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

2 batches, original order preserved, dimensions checked, retry bounded. Never mix models silently.

</details>

---

## Day 076 — Similarity experiment

**Understand:** Similarity experiments compare retrieval under controlled input and metric choices.

**Trace this example:**

```text
q=[1,0]; d1=[0.9,0.1]; d2=[0,1]
```

**Your independent exercise:** Rank 4 synthetic vectors, compare cosine and Euclidean; add exact tie and document tie-break.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

d1 above d2 by cosine; stable tie-break by ID. Report scores and metric, not probabilities.

</details>

---

## Day 077 — Independent retrieval exercise

**Understand:** Retrieval returns candidate documents before generation; top-k controls breadth and context cost.

**Trace this example:**

```text
search(q,k=2) → [(doc1,score1),(doc4,score4)]
```

**Your independent exercise:** Implement brute-force top-k on five vectors and test k=0, k>n, empty corpus.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Return at most n, reject negative k, sorted descending for cosine. No model needed.

</details>

---

## Day 078 — Week 13 assessment

**Understand:** Assessment combines vector math, embedding abstraction and deterministic ranking.

**Trace this example:**

```text
q=[1,0], a=[1,0], b=[0,1], c=[1,1]
```

**Your independent exercise:** Build ranker and fake embedding client, test dimension mismatch, zero norm and ties.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Ranking a,c,b with cosine 1,.707,0. Clear error policy and independent explanation; apply rubric.

</details>

---

## Day 079 — Vector database concepts

**Understand:** A vector DB stores vector plus ID and metadata; ANN trades exact recall for speed. It is not the embedding model.

**Trace this example:**

```text
upsert(id='doc1',vector=[...],metadata={'team':'ops'})
```

**Your independent exercise:** Design schema for 10 synthetic runbooks, including source, version, team and chunk ID.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Unique stable IDs and model/version metadata; filterable authorization fields; no PII.

</details>

---

## Day 080 — Store and query vectors

**Understand:** Store and query using same embedding model and dimension. Metric conventions vary (distance vs similarity).

**Trace this example:**

```text
query vector → top k IDs + distance + metadata
```

**Your independent exercise:** Use in-memory collection or local vector store; insert 5 docs, update one and retrieve.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Expected nearest record, no duplicate IDs on upsert; handle empty result and dimension mismatch.

</details>

---

## Day 081 — Metadata filters

**Understand:** Metadata filters restrict retrieval before/with similarity; authorization must be enforced independently of model.

**Trace this example:**

```text
filter: team='ops' AND active=true
```

**Your independent exercise:** Query similar docs with allowed and forbidden teams; assert forbidden content never enters prompt.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Only permitted IDs returned; empty result yields no answer. Do not trust client-provided team without verification.

</details>

---

## Day 082 — Index and performance

**Understand:** Indexing speeds search but costs build time/storage and may reduce recall. Benchmark exact versus approximate if available.

**Trace this example:**

```text
compare recall@k and p95 latency across same queries
```

**Your independent exercise:** Measure brute-force baseline on generated data; optionally compare local ANN index.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Report corpus size, hardware, parameters, repeat counts and measured tradeoff; no fabricated speedups.

</details>

---

## Day 083 — Retrieval metrics

**Understand:** Recall@k measures fraction of relevant items retrieved; precision@k measures fraction retrieved that are relevant.

**Trace this example:**

```text
Relevant={a,b,c}; retrieved=[a,x,b] → recall=2/3, precision=2/3
```

**Your independent exercise:** Compute recall, precision and MRR for 3 labeled queries; define behavior with no relevant docs.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

For first relevant at rank 2, RR=.5; average across queries. Explicit zero-denominator convention.

</details>

---

## Day 084 — Week 14 assessment

**Understand:** Assessment checks store operations, access filtering and evaluation.

**Trace this example:**

```text
Query expected a,b; candidate list a,x,b; x unauthorized.
```

**Your independent exercise:** Implement filtered retrieval and metrics; show adversarial cross-team query.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

x absent before prompt; expected recall 1 for [a,b]; no unauthorized results. Apply rubric.

</details>

---

## Day 085 — Document ingestion

**Understand:** Ingestion turns source documents into normalized records with provenance and stable IDs.

**Trace this example:**

```text
file→parse→normalize→doc_id,content,source,version
```

**Your independent exercise:** Ingest three local Markdown fixtures including empty and malformed input; calculate content hashes.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Stable IDs, changed hash on edit, explicit reject/skip reasons, source preserved.

</details>

---

## Day 086 — Chunking strategy

**Understand:** Chunking balances context coherence against retrieval granularity; overlap reduces boundary loss but duplicates content.

**Trace this example:**

```text
words=10, size=4, overlap=1 → starts 0,3,6
```

**Your independent exercise:** Implement sliding-window chunks, validate overlap<size, preserve offsets; test short and empty inputs.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Chunks [0:4],[3:7],[6:10]; avoid infinite loops and accidental extra partial chunks.

</details>

---

## Day 087 — PostgreSQL pgvector

**Understand:** pgvector adds vector types and distance operations to PostgreSQL; choose dimensionality and metric.

**Trace this example:**

```text
SELECT id FROM chunks ORDER BY embedding <=> :query LIMIT 3;
```

**Your independent exercise:** Create local test table or mock schema; insert synthetic 3D vectors and query cosine distance.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Lower distance means closer; parameterize query; match dimensions and extension/version.

</details>

---

## Day 088 — Index and refresh

**Understand:** Refresh updates stale chunks and removes deleted sources; transactional replacement avoids mixed versions.

**Trace this example:**

```text
old v1 chunks→stage v2→validate→swap→delete v1
```

**Your independent exercise:** Simulate edited doc and deleted doc; test interrupted refresh and rerun.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

No stale chunks after successful commit; failed refresh retains consistent old data; stable IDs/dedupe.

</details>

---

## Day 089 — Chunking evaluation

**Understand:** Chunk evaluation compares candidate sizes on fixed queries using retrieval metrics and token cost.

**Trace this example:**

```text
size 100 vs 250 tokens; same corpus/query labels
```

**Your independent exercise:** Run two chunk configurations on local fixtures; record recall@k, duplicate hits and context size.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Choose based on measured evidence; no universal best size. Avoid tuning on final held-out queries.

</details>

---

## Day 090 — Week 15 assessment

**Understand:** Assessment integrates ingestion, chunking, storage and refresh.

**Trace this example:**

```text
Runbook v1→v2; query old wording; one doc removed.
```

**Your independent exercise:** Implement local pipeline with stable provenance and refresh tests; compute retrieval metric.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

No stale/deleted content; chunk offsets recover source; deterministic tests; apply rubric.

</details>

---

## Day 091 — RAG architecture

**Understand:** RAG retrieves relevant context and generates an answer conditioned on it; each stage is independently testable.

**Trace this example:**

```text
question→embed→retrieve+filter→context→LLM→validate citations
```

**Your independent exercise:** Build a fake end-to-end pipeline for three runbooks and four questions.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Relevant IDs retrieved; unsupported query returns insufficient evidence; separate retrieval and generation errors.

</details>

---

## Day 092 — Grounded answers

**Understand:** Grounded answers cite provided source identifiers and abstain when evidence is insufficient.

**Trace this example:**

```text
Answer: restart only after approval. Source: runbook-2#chunk-3.
```

**Your independent exercise:** Mock supported, contradicted and unsupported questions; validate citations exist in authorized retrieved set.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Unknown facts not invented; cite only retrieved source IDs. Citation existence alone does not prove support.

</details>

---

## Day 093 — Retrieval/generation evaluation

**Understand:** RAG evaluation separates retrieval recall from answer faithfulness and correctness; include abstention tests.

**Trace this example:**

```text
missed document→retrieval failure; retrieved but invented answer→generation failure
```

**Your independent exercise:** Create 12 labeled Q/A examples with relevant source IDs, expected abstentions, and manual scoring rubric.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Report retrieval metrics and answer/support counts separately. Avoid relying solely on LLM judge.

</details>

---

## Day 094 — Knowledge assistant P4

**Understand:** P4 knowledge assistant uses documented corpus, ingestion, retrieval, answer contract and guardrails.

**Trace this example:**

```text
synthetic runbooks→vector index→search→cited Q/A API
```

**Your independent exercise:** Integrate local/fake model, access filter, source links and unknown answer fallback; demo with 5 queries.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Reproducible demo; cited answers and abstention, access tests and no sensitive documents.

</details>

---

## Day 095 — Deployment and documentation

**Understand:** Deployment needs rebuild instructions, index version, health checks, configuration and safe update process.

**Trace this example:**

```text
README: ingest→run→query→test→refresh
```

**Your independent exercise:** Package P4 locally, write index refresh instructions, add health/ready check and sanitized screenshots.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Fresh user can reproduce with fixtures; no paid provider required for tests; measured limits documented.

</details>

---

## Day 096 — Phase 4 milestone

**Understand:** Milestone tests independent modification and end-to-end evidence.

**Trace this example:**

```text
Variant: add active-version filter and test stale content.
```

**Your independent exercise:** Demo P4, update runbook, verify new citation and unsupported question; explain retrieval metrics.

- [ ] Predict output / design before coding.
- [ ] Implement and test independently.
- [ ] Explain the result, edge case and correction.

<details><summary>Check expected result / pitfalls</summary>

Gate ≥80, independence ≥14/20, required safety tests pass; revise if not met.

</details>

---

