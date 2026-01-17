```md
# Retrieval Pipeline Strategies in Production-Grade RAG Systems
## (Algorithms and Techniques by Phase)

---

## Executive Summary

Serious production RAG systems treat retrieval as a **multi-stage evidence selection pipeline**, not a single vector search. Each phase optimizes a *different objective* (recall, precision, coverage, reasoning quality), and therefore uses **different algorithms**. Collapsing these phases leads to predictable failures: missed evidence, redundancy, brittle answers, and uncontrolled cost.

---

## Canonical Pipeline

```

User Query
→ Phase 0: Query Conditioning
→ Phase 1: Broad Recall Retrieval
→ Phase 2: Precision Re-ranking
→ Phase 3: Evidence Shaping (Extractive Compression)
→ Phase 4: Context Assembly
→ LLM Inference

```

---

## Phase 0 — Query Conditioning (Recall Amplification)

**Objective**  
Improve recall without making relevance decisions.

### Algorithms & Techniques

#### 0.1 LLM-Based Query Rewriting (Most Common)
- Standalone question rewriting
- Ambiguity removal
- Clarification of implicit intent
- Typically produces 1–3 variants

**Pattern**
```

Original Query → {Rewrite₁, Rewrite₂, Rewrite₃}

```

Used by: LangChain, LlamaIndex, Perplexity-style systems

---

#### 0.2 Query Decomposition (Sub-question Generation)
- LLM decomposes complex queries into atomic sub-questions
- Each sub-query retrieved independently
- Results unioned downstream

Example:
```

“How does OAuth token expiration and refresh work?”
→

* What is OAuth token expiration?
* How do clients detect expiration?
* How do refresh tokens work?

```

---

#### 0.3 Multi-Query Expansion (Ensemble Recall)
- Paraphrase generation
- Semantic variants
- Each variant retrieves independently

Algorithms:
- LLM paraphrase generation
- Embedding-space neighborhood expansion

---

#### 0.4 Entity & Concept Normalization
- Named Entity Recognition (NER)
- Acronym expansion
- Canonical ID mapping
- Ontology-based normalization (where available)

---

## Phase 1 — Broad Recall Retrieval

**Objective**  
Maximize recall: *do not miss relevant information*.

### Algorithms

#### 1.1 Dense Retrieval (ANN)
- HNSW (Hierarchical Navigable Small World)
- IVF / IVF-PQ
- ScaNN
- DiskANN

Used by: FAISS, OpenSearch, Pinecone, Vertex AI Matching Engine

---

#### 1.2 Sparse Retrieval (Lexical)
- BM25 / BM25F
- SPLADE (learned sparse representations)

Strengths:
- Exact token matches
- IDs, error codes, numeric values

---

#### 1.3 Hybrid Retrieval
- Dense + Sparse fusion
- Reciprocal Rank Fusion (RRF)
- Weighted linear fusion

Purpose:
- Prevent embedding blind spots

---

#### 1.4 Hierarchical Retrieval
- Document-level embeddings
- Section-level embeddings
- Chunk-level embeddings
- Parent-child expansion

Prevents over-fragmentation of long documents.

---

**Output:**  
Typically 100–500 candidate chunks.

---

## Phase 2 — Precision Re-ranking

**Objective**  
Select the most relevant candidates with high precision.

### Algorithms

#### 2.1 Cross-Encoder Ranking
- Joint (query, chunk) encoding
- monoBERT-style rankers
- ColBERT (late interaction)

Strength:
- Best relevance accuracy

Cost:
- Expensive, used on reduced candidate set

---

#### 2.2 LLM-Based Relevance Scoring
- Pointwise scoring (0–5 relevance)
- Pairwise comparisons
- Batched prompts for cost control

Often used when:
- Domain nuance matters
- Explainability is required

---

#### 2.3 Learning-to-Rank (LTR)
- Gradient-boosted trees
- Neural LTR models

Features:
- Dense similarity score
- Sparse score
- Metadata (recency, section type)
- Document authority

---

**Output:**  
Typically 5–20 top-ranked chunks.  
**Final chunk ranking ends here.**

---

## Phase 3 — Evidence Shaping (Extractive Compression)

**Objective**  
Produce a **minimal, faithful evidence set** under token constraints.

This phase does *not* change relevance — it changes **presentation for reasoning**.

---

### 3.1 Sliding-Window Merge
- Neighbor expansion: (i−1, i, i+1)
- Section-bound windowing
- Overlap deduplication

Purpose:
- Restore continuity broken by chunking

---

### 3.2 Span Scoring (Intra-Chunk Selection)

**Algorithms**
- Sentence-level embedding similarity
- Cross-encoder span scoring
- LLM-based relevance labeling

Unit:
- Sentences, paragraphs, bullet lists

---

### 3.3 Coverage-Constrained Selection (Knapsack-Style)

**Objective**
Maximize conceptual coverage under a token budget.

Algorithms:
- Greedy maximum coverage
- Maximal Marginal Relevance (MMR)
- Submodular optimization approximations

Prevents:
- Redundant evidence
- Missing orthogonal facts

---

### 3.4 Structure-Aware Extraction

Rules:
- Preserve definitions
- Keep lists intact
- Prefer normative language (“must”, “shall”)
- Respect section hierarchy

Critical for:
- Specs
- APIs
- Legal and policy documents

---

## Phase 4 — Context Assembly

**Objective**  
Package evidence in a form aligned with LLM reasoning.

### Algorithms & Heuristics

#### 4.1 Ordering
- Definitions → constraints → procedures → examples

#### 4.2 Token Budget Optimization
- Greedy packing
- Priority-based truncation

#### 4.3 Provenance Tagging
- Section headers
- Document attribution
- Source markers

---

## Common Production Patterns

### Pattern A — Two-Stage Dense Retrieval
```

ANN → Cross-Encoder → LLM

```

---

### Pattern B — Hybrid + Re-rank (Enterprise Default)
```

BM25 + Dense → RRF → Cross-Encoder → Evidence Shaping → LLM

```

---

### Pattern C — Hierarchical Retrieval
```

Document → Section → Chunk → Re-rank → Compress → LLM

```

---

### Pattern D — Agentic / Multi-Pass Retrieval
```

Draft Answer → Gap Detection → Follow-up Retrieval → Refinement

```

---

## What Serious Systems Avoid

- Single-shot vector retrieval
- Increasing `top_k` to fix precision
- Early summarization
- Ignoring document structure
- Treating retrieval as prompt engineering

---

## Evaluation Alignment

| Phase | Metrics |
|----|----|
| Recall | Recall@K |
| Re-ranking | MRR, NDCG |
| Compression | Coverage, Faithfulness |
| End-to-End | Exact Match, Answer Completeness |

---

## One-Sentence Architectural Summary

**Production RAG systems treat retrieval as a multi-stage evidence selection pipeline, where recall, precision, and reasoning constraints are optimized independently and composed deliberately.**
```
