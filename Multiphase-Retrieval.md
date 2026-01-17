```md
# Retrieval Pipeline Strategies in Production-Grade RAG Systems

## Executive Summary
Serious production RAG systems treat retrieval as a multi-stage evidence selection pipeline, not a single vector search. Each phase optimizes a different objective (recall, precision, coverage, reasoning quality) and therefore uses different algorithms. Collapsing these phases leads to predictable failures: missed evidence, redundancy, brittle answers, and uncontrolled cost.

## Canonical Pipeline
- User Query
  - Phase 0: Query Conditioning
    - Query rewriting
    - Query decomposition
    - Multi-query expansion
    - Entity and concept normalization
  - Phase 1: Broad Recall Retrieval
    - Dense retrieval (ANN)
    - Sparse retrieval (lexical)
    - Hybrid retrieval
    - Hierarchical retrieval
  - Phase 2: Precision Re-ranking
    - Cross-encoder ranking
    - LLM-based relevance scoring
    - Learning-to-rank models
  - Phase 3: Evidence Shaping (Extractive Compression)
    - Sliding-window merge
    - Span scoring
    - Coverage-constrained selection
    - Structure-aware extraction
  - Phase 4: Context Assembly
    - Ordering heuristics
    - Token budget optimization
    - Provenance tagging
- LLM Inference

## Phase 0 — Query Conditioning (Recall Amplification)
Objective: Improve recall without making relevance decisions.

Algorithms and Techniques:
- LLM-based query rewriting: standalone question rewriting, ambiguity removal, clarification of implicit intent; typically produces 1–3 variants.
- Query decomposition: LLM decomposes complex queries into atomic sub-questions; each sub-query is retrieved independently and results are unioned.
- Multi-query expansion: paraphrase generation and semantic variants; each variant retrieves independently.
- Entity and concept normalization: named entity recognition, acronym expansion, canonical ID mapping, ontology-based normalization.

## Phase 1 — Broad Recall Retrieval
Objective: Maximize recall and avoid missing relevant information.

Algorithms:
- Dense retrieval (ANN): HNSW, IVF/IVF-PQ, ScaNN, DiskANN.
- Sparse retrieval (lexical): BM25, BM25F, SPLADE.
- Hybrid retrieval: dense + sparse fusion, reciprocal rank fusion (RRF), weighted linear fusion.
- Hierarchical retrieval: document-level embeddings, section-level embeddings, chunk-level embeddings with parent-child expansion.

Output: Typically 100–500 candidate chunks.

## Phase 2 — Precision Re-ranking
Objective: Select the most relevant candidates with high precision.

Algorithms:
- Cross-encoder ranking: joint (query, chunk) encoding using monoBERT-style rankers or ColBERT (late interaction).
- LLM-based relevance scoring: pointwise scoring or pairwise comparisons, usually batched for cost control.
- Learning-to-rank (LTR): gradient-boosted trees or neural LTR models combining dense scores, sparse scores, metadata, and document authority.

Output: Typically 5–20 top-ranked chunks. Final chunk ranking ends here.

## Phase 3 — Evidence Shaping (Extractive Compression)
Objective: Produce a minimal, faithful evidence set under token constraints. This phase does not change relevance; it changes presentation for reasoning.

Algorithms:
- Sliding-window merge: neighbor expansion (i−1, i, i+1), section-bound windowing, overlap deduplication.
- Span scoring: sentence-level embedding similarity, cross-encoder span scoring, or LLM-based relevance labeling.
- Coverage-constrained selection (knapsack-style): greedy maximum coverage, maximal marginal relevance (MMR), submodular optimization approximations.
- Structure-aware extraction: preserve definitions, keep lists intact, prefer normative language (“must”, “shall”), respect section hierarchy.

## Phase 4 — Context Assembly
Objective: Package evidence in a form aligned with LLM reasoning.

Algorithms and Heuristics:
- Ordering heuristics: definitions → constraints → procedures → examples.
- Token budget optimization: greedy packing, priority-based truncation.
- Provenance tagging: section headers, document attribution, source markers.

## Common Production Patterns
- Two-stage dense retrieval: ANN → Cross-Encoder → LLM.
- Hybrid + re-rank (enterprise default): BM25 + Dense → RRF → Cross-Encoder → Evidence Shaping → LLM.
- Hierarchical retrieval: Document → Section → Chunk → Re-rank → Compress → LLM.
- Agentic or multi-pass retrieval: Draft Answer → Gap Detection → Follow-up Retrieval → Refinement.

## What Serious Systems Avoid
- Single-shot vector retrieval.
- Increasing top-k to compensate for poor precision.
- Early summarization before relevance is known.
- Ignoring document structure.
- Treating retrieval as a prompt-engineering problem.

## Evaluation Alignment
- Recall: Recall@K.
- Re-ranking: MRR, NDCG.
- Compression: Coverage, faithfulness.
- End-to-end: Exact match, answer completeness.

## One-Sentence Architectural Summary
Production RAG systems treat retrieval as a multi-stage evidence selection pipeline, where recall, precision, and reasoning constraints are optimized independently and composed deliberately.
```
