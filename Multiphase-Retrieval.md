```md
# Production RAG: Multi-Stage Evidence Selection Architecture

## Executive Summary

Production-grade RAG systems implement retrieval as a composable, multi-objective pipeline where each stage optimizes a distinct constraint: recall, precision, faithfulness, or reasoning efficiency. Single-stage vector search predictably fails through missed evidence, noise accumulation, hallucination, and cost explosion. This document defines the canonical architecture for serious deployments.

## Canonical Pipeline Architecture

- **User Query**
  - **Phase 0: Query Conditioning** (Recall Amplification)
    - Query rewriting
      - Standalone question clarification
      - Ambiguity removal
      - Implicit intent extraction
      - Produces 1–3 query variants
    - Query decomposition
      - Break complex queries into atomic sub-questions
      - Retrieve each sub-query independently
      - Union results across sub-queries
    - Multi-query expansion
      - Paraphrase generation
      - Semantic variant creation
      - Parallel retrieval across variants
    - Entity and concept normalization
      - Named entity recognition (NER)
      - Acronym expansion
      - Canonical ID mapping
      - Ontology-based normalization
  - **Phase 1: Broad Recall Retrieval** (Candidate Generation)
    - Dense retrieval (ANN)
      - HNSW (Hierarchical Navigable Small World)
      - IVF/IVF-PQ (Inverted File with Product Quantization)
      - ScaNN (Scalable Nearest Neighbors)
      - DiskANN
    - Sparse retrieval (lexical)
      - BM25
      - BM25F
      - SPLADE
    - Hybrid retrieval
      - Dense + sparse fusion
      - Reciprocal rank fusion (RRF)
      - Weighted linear fusion
    - Hierarchical retrieval
      - Document-level embeddings
      - Section-level embeddings
      - Chunk-level embeddings
      - Parent-child expansion
    - **Output:** 100–500 candidate chunks
  - **Phase 2: Precision Re-ranking** (Relevance Filtering)
    - Cross-encoder ranking
      - Joint (query, chunk) encoding
      - MonoBERT-style rankers
      - ColBERT (late interaction)
    - LLM-based relevance scoring
      - Pointwise scoring
      - Pairwise comparisons
      - Batched for cost control
    - Learning-to-rank (LTR)
      - Gradient-boosted trees
      - Neural LTR models
      - Feature combination: dense scores, sparse scores, metadata, document authority
    - **Output:** 5–20 top-ranked chunks (final ranking)
  - **Phase 3: Evidence Synthesis** (Compression + Grounding)
    - Sliding-window merge
      - Neighbor expansion (i−1, i, i+1)
      - Section-bound windowing
      - Overlap deduplication
    - Span scoring
      - Sentence-level embedding similarity
      - Cross-encoder span scoring
      - LLM-based relevance labeling
    - Coverage-constrained selection
      - Greedy maximum coverage
      - Maximal marginal relevance (MMR)
      - Submodular optimization approximations
    - Structure-aware extraction
      - Preserve definitions
      - Keep lists intact
      - Prefer normative language ("must", "shall")
      - Respect section hierarchy
    - **Objective:** Produce minimal, faithful evidence set under token constraints without changing relevance
  - **Phase 4: Context Assembly** (LLM Optimization)
    - Ordering heuristics
      - Definitions first
      - Then constraints
      - Then procedures
      - Then examples
    - Token budget optimization
      - Greedy packing
      - Priority-based truncation
    - Provenance tagging
      - Section headers
      - Document attribution
      - Source markers
    - **Objective:** Package evidence aligned with LLM reasoning patterns
  - **LLM Inference**
  - **Phase 5: Answer Validation** (Post-Generation)
    - Hallucination detection
      - Claim verification against retrieved chunks
      - Entailment checking
    - Citation accuracy verification
      - Source-claim alignment
      - Attribution correctness
    - Confidence scoring
      - Answer quality estimation
      - Uncertainty quantification
    - Fallback strategies
      - Low-confidence handling
      - Clarification requests
      - "Cannot answer" responses

## Common Production Patterns

- **Two-stage dense retrieval**
  - ANN → Cross-Encoder → LLM
- **Hybrid + re-rank (enterprise default)**
  - BM25 + Dense → RRF → Cross-Encoder → Evidence Shaping → LLM
- **Hierarchical retrieval**
  - Document → Section → Chunk → Re-rank → Compress → LLM
- **Agentic multi-pass retrieval**
  - Draft Answer → Gap Detection → Follow-up Retrieval → Refinement

## What Production Systems Avoid

- **Single-shot vector retrieval**
  - Conflates recall and precision objectives
  - No recourse when evidence is missed
- **Increasing top-k as a solution**
  - Compensation for poor precision
  - Wastes token budget on noise
- **Early summarization**
  - Before relevance is established
  - Irreversible information loss
- **Structure-agnostic chunking**
  - Ignoring document hierarchy
  - Breaking semantic units (lists, definitions, procedures)
- **Prompt engineering as retrieval**
  - Treating fundamental architecture problems as tuning issues
  - No systematic improvement path

## Evaluation Framework by Phase

- **Phase 0 (Query Conditioning)**
  - Query variant quality
  - Decomposition correctness
- **Phase 1 (Recall)**
  - Recall@K (K=100, 500)
  - Coverage of ground-truth evidence
- **Phase 2 (Re-ranking)**
  - MRR (Mean Reciprocal Rank)
  - NDCG (Normalized Discounted Cumulative Gain)
- **Phase 3 (Evidence Synthesis)**
  - Coverage (information preserved)
  - Faithfulness (no hallucinated content)
  - Compression ratio
- **Phase 4 (Context Assembly)**
  - Token efficiency
  - Provenance completeness
- **Phase 5 (Validation)**
  - Hallucination rate
  - Citation accuracy
- **End-to-End**
  - Exact match
  - Answer completeness
  - Latency (P50, P99)
  - Cost per query

## Adaptive Pipeline Design

Production systems implement **query-dependent routing**:

- **Simple factual queries**
  - Skip expensive re-ranking
  - Direct: Dense Retrieval → LLM
- **Complex analytical queries**
  - Full pipeline with validation
  - Include multi-pass refinement
- **High-stakes queries (legal, medical, financial)**
  - Maximum validation
  - Multiple retrieval strategies
  - Confidence thresholds for answer quality

## Observability Requirements

Every production pipeline must instrument:

- **Per-phase metrics**
  - Latency breakdown
  - Quality scores at each stage
  - Candidate set sizes
- **Failure mode detection**
  - Recall failures (missed evidence)
  - Precision failures (noise in top-k)
  - Synthesis failures (lost information)
  - Validation failures (hallucinations)
- **A/B testing infrastructure**
  - Compare pipeline variants
  - Measure impact of algorithm changes
- **Cost tracking**
  - Per-phase computational cost
  - LLM inference cost
  - Total cost per query

## Architectural Principles

1. **Separation of concerns**
   - Each phase has one job
   - No phase compensates for upstream failures
2. **Composability**
   - Phases can be swapped, skipped, or parallelized
   - Standardized interfaces between stages
3. **Observability**
   - Every decision is logged
   - Every failure mode is detectable
4. **Adaptivity**
   - Pipeline depth varies by query complexity
   - Cost-quality trade-offs are explicit
5. **Faithfulness over fluency**
   - Preserve evidence provenance
   - Detect and reject hallucinations
   - Prefer "cannot answer" to wrong answers

## One-Sentence Summary

Production RAG systems treat retrieval as a multi-stage evidence selection pipeline where recall, precision, synthesis, and reasoning constraints are optimized independently using specialized algorithms and composed deliberately through observable, adaptive architectures.
```