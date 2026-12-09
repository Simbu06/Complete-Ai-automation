# Phase 4 — RAG & knowledge systems

Future daily detail is a proposed expansion of the recovered original sequence, not a transcript. Six core days per week, 120 minutes each; seventh day flexible recovery/rest. Daily allocation: 25m concepts + 30m guided implementation + 45m independent practice + 20m tests/explanation/notes. Assessment days: 15m read + 65m closed-book implementation + 25m tests + 15m explanation unless a mock specifies its own 120m allocation. Stop if gate not met; see [assessment policy](../assessments/README.md).

## Week 13: Embeddings

Prerequisite: Phase 3 passed. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 073 — Embedding intuition

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Explain text-to-vector representation, dimensions, semantic similarity and model dependence; compare lexical vs semantic matches.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 73: Embedding intuition, prerequisite Phase 3 passed. Start with a diagnostic and simple example, then guide this task: Explain text-to-vector representation, dimensions, semantic similarity and model dependence; compare lexical vs semantic matches. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 074 — Vector math essentials

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Compute cosine similarity for small vectors; compare dot product and Euclidean distance; handle zero vector.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 74: Vector math essentials, prerequisite Day 73. Start with a diagnostic and simple example, then guide this task: Compute cosine similarity for small vectors; compare dot product and Euclidean distance; handle zero vector. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 075 — Embedding API and batching

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Embed synthetic policy paragraphs with configurable provider or local mock; preserve ID, model version and metadata.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 75: Embedding API and batching, prerequisite Day 74. Start with a diagnostic and simple example, then guide this task: Embed synthetic policy paragraphs with configurable provider or local mock; preserve ID, model version and metadata. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 076 — Similarity experiment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Rank sample queries and inspect irrelevant hits; distinguish embeddings from generated answers.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 76: Similarity experiment, prerequisite Day 75. Start with a diagnostic and simple example, then guide this task: Rank sample queries and inspect irrelevant hits; distinguish embeddings from generated answers. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 077 — Independent retrieval exercise

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Build in-memory vector search with top-k, deterministic tie order and empty corpus handling.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 77: Independent retrieval exercise, prerequisite Day 76. Start with a diagnostic and simple example, then guide this task: Build in-memory vector search with top-k, deterministic tie order and empty corpus handling. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 078 — Week 13 assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Implement cosine/top-k retrieval on fixed vectors, calculate expected ranking, explain embedding-model consistency.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 78: Week 13 assessment, prerequisite Day 77. Start with a diagnostic and simple example, then guide this task: Implement cosine/top-k retrieval on fixed vectors, calculate expected ranking, explain embedding-model consistency. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 13 assessment answer / expected evidence (open after attempt)</summary>

Expected: cosine = dot/(norms), zero vector handled explicitly, ranking matches fixture, query/document embeddings same compatible model/dimension.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What is an embedding?** Numeric vector representing features learned by a model.
2. **Why cosine?** Compares direction independent of magnitude; metric must match embedding model assumptions.
3. **What changes when embedding model changes?** Re-embed documents/queries with compatible model, version index and evaluate before migration.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 14: Vector databases and semantic search

Prerequisite: Week 13 gate. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 079 — Vector database concepts

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Compare vector store vs relational DB, exact vs approximate nearest neighbors, metadata and persistence.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 79: Vector database concepts, prerequisite Week 13 gate. Start with a diagnostic and simple example, then guide this task: Compare vector store vs relational DB, exact vs approximate nearest neighbors, metadata and persistence. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 080 — Store and query vectors

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Create local vector index with chosen local tool or simple in-memory adapter; insert IDs and query top-k.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 80: Store and query vectors, prerequisite Day 79. Start with a diagnostic and simple example, then guide this task: Create local vector index with chosen local tool or simple in-memory adapter; insert IDs and query top-k. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 081 — Metadata filters

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Filter by source/department/version before or during retrieval, validate access rules.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 81: Metadata filters, prerequisite Day 80. Start with a diagnostic and simple example, then guide this task: Filter by source/department/version before or during retrieval, validate access rules. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 082 — Index and performance

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Explain approximate search recall/latency tradeoff; benchmark small exact baseline vs available approximate index.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 82: Index and performance, prerequisite Day 81. Start with a diagnostic and simple example, then guide this task: Explain approximate search recall/latency tradeoff; benchmark small exact baseline vs available approximate index. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 083 — Retrieval metrics

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Label relevant documents, calculate recall@k, precision@k and MRR for synthetic queries; inspect misses.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 83: Retrieval metrics, prerequisite Day 82. Start with a diagnostic and simple example, then guide this task: Label relevant documents, calculate recall@k, precision@k and MRR for synthetic queries; inspect misses. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 084 — Week 14 assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Build persistent retriever with metadata filter and test top-k; report recall@k and discuss privacy.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 84: Week 14 assessment, prerequisite Day 83. Start with a diagnostic and simple example, then guide this task: Build persistent retriever with metadata filter and test top-k; report recall@k and discuss privacy. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 14 assessment answer / expected evidence (open after attempt)</summary>

Expected: authorized metadata only, stable IDs, restart persistence, recall@k = retrieved relevant / all relevant; empty index safe; record latency.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What is top-k?** The k highest-ranked candidates according to retrieval score.
2. **Precision vs recall?** Precision relevant returned / returned; recall relevant returned / all relevant.
3. **How prevent cross-tenant retrieval?** Enforce tenant permissions in server-side query/filter and test isolation; don't rely on prompt.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 15: Chunking and pgvector

Prerequisite: Week 14 gate. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 085 — Document ingestion

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Load synthetic text/Markdown and metadata; normalize, hash content and reject unsupported files.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 85: Document ingestion, prerequisite Week 14 gate. Start with a diagnostic and simple example, then guide this task: Load synthetic text/Markdown and metadata; normalize, hash content and reject unsupported files. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 086 — Chunking strategy

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Implement fixed-size and paragraph-aware chunks with optional overlap; preserve source ID, offsets and version.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 86: Chunking strategy, prerequisite Day 85. Start with a diagnostic and simple example, then guide this task: Implement fixed-size and paragraph-aware chunks with optional overlap; preserve source ID, offsets and version. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 087 — PostgreSQL pgvector

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Run local PostgreSQL with pgvector; create vector column matching dimension, insert and search with compatible distance operator.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 87: PostgreSQL pgvector, prerequisite Day 86. Start with a diagnostic and simple example, then guide this task: Run local PostgreSQL with pgvector; create vector column matching dimension, insert and search with compatible distance operator. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 088 — Index and refresh

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Compare exact search and available ANN index; design upsert/delete/re-embed for changed document, maintain model version.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 88: Index and refresh, prerequisite Day 87. Start with a diagnostic and simple example, then guide this task: Compare exact search and available ANN index; design upsert/delete/re-embed for changed document, maintain model version. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 089 — Chunking evaluation

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Compare two chunk sizes/overlap using labeled queries, record recall, duplicate hits and context token budget.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 89: Chunking evaluation, prerequisite Day 88. Start with a diagnostic and simple example, then guide this task: Compare two chunk sizes/overlap using labeled queries, record recall, duplicate hits and context token budget. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 090 — Week 15 assessment

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Ingest two versioned documents, chunk/store/retrieve with citations and update one doc; verify stale chunk removed.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 90: Week 15 assessment, prerequisite Day 89. Start with a diagnostic and simple example, then guide this task: Ingest two versioned documents, chunk/store/retrieve with citations and update one doc; verify stale chunk removed. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 15 assessment answer / expected evidence (open after attempt)</summary>

Expected: deterministic chunk IDs or stable versioned replacement, correct vector dimension, old version excluded/deleted, citations link exact source offsets, recall comparison reproducible.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **Why chunk documents?** Fit retrieval and model context while preserving useful semantic units.
2. **Overlap tradeoff?** Protect boundary information but increases cost and redundancy.
3. **How handle changed source?** Hash/version source, re-embed changed chunks, retire obsolete ones atomically and evaluate.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

## Week 16: RAG and knowledge assistant project

Prerequisite: Weeks 13–15 gates. Use synthetic data, current official docs and a fake model for offline tests. Record output in progress tracker.

### Day 091 — RAG architecture

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Build query -> retrieve -> context -> generate -> validate citations; contrast RAG with fine-tuning and plain prompting.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 91: RAG architecture, prerequisite Weeks 13–15 gates. Start with a diagnostic and simple example, then guide this task: Build query -> retrieve -> context -> generate -> validate citations; contrast RAG with fine-tuning and plain prompting. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 092 — Grounded answers

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Construct prompt using retrieved excerpts and source IDs; abstain when evidence insufficient; test conflicting documents.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 92: Grounded answers, prerequisite Day 91. Start with a diagnostic and simple example, then guide this task: Construct prompt using retrieved excerpts and source IDs; abstain when evidence insufficient; test conflicting documents. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 093 — Retrieval/generation evaluation

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Measure recall@k, answer correctness, citation support and abstention on held-out set; distinguish retrieval vs generation failures.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 93: Retrieval/generation evaluation, prerequisite Day 92. Start with a diagnostic and simple example, then guide this task: Measure recall@k, answer correctness, citation support and abstention on held-out set; distinguish retrieval vs generation failures. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 094 — Knowledge assistant P4

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Integrate ingestion, pgvector, FastAPI search/ask endpoints, permissions filter and fake model tests.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 94: Knowledge assistant P4, prerequisite Day 93. Start with a diagnostic and simple example, then guide this task: Integrate ingestion, pgvector, FastAPI search/ask endpoints, permissions filter and fake model tests. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 095 — Deployment and documentation

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Local compose demo, versioned corpus, re-index command, sample Q&A, limitations, prompt injection tests.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 95: Deployment and documentation, prerequisite Day 94. Start with a diagnostic and simple example, then guide this task: Local compose demo, versioned corpus, re-index command, sample Q&A, limitations, prompt injection tests. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

### Day 096 — Phase 4 milestone

- [ ] Learn and explain the topic in your own words.
- [ ] Practice: Demo P4; independent change to ingestion, trace failed query, show citations and no-evidence abstention.
- [ ] Save runnable work, tests or notes; demonstrate independently and log gaps.
- **Mentor prompt:** "Using this repository's mentoring rules, teach me Day 96: Phase 4 milestone, prerequisite Day 95. Start with a diagnostic and simple example, then guide this task: Demo P4; independent change to ingestion, trace failed query, show citations and no-evidence abstention. Give exercises without revealing answers; test edge cases and score my submission. End with a progress record and next step."

<details><summary>Week 16 assessment answer / expected evidence (open after attempt)</summary>

Expected: project tests pass; citations point to retrieved authorized source, unsupported claims flagged/abstained, changed source reflected, retrieval and generation metrics separately reported.

</details>

**Interview practice (beginner / intermediate / advanced):**

1. **What is RAG?** Retrieve relevant external context before generating a response, improving access to grounded information.
2. **Why not fine-tune for changing facts?** Retrieval updates source knowledge without retraining; fine-tuning changes behavior, not reliable factual recall.
3. **Relevant retrieval but wrong answer: what now?** Inspect prompt/context, citation and answer validation; evaluate generation separately from retrieval.

**Revision:** Reattempt the failed task with changed input after 1, 3 and 7 days; explain the bug and add a regression test before passing.

