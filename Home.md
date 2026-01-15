### **1. Core RAG & AI Concepts**

* **RAG Architecture:** Understanding Retrieval, Augmentation, and Generation components.
* **Failure Analysis:** Diagnosing hallucinations, recall failures, and context window issues.
* **Embeddings:** Understanding vector representations, dimensionality, and distance metrics (Cosine, Euclidean).
* **Retrieval Strategies:** Dense (Vector) vs. Sparse (BM25/Keyword) vs. Hybrid search.
* **Re-ranking:** Using Cross-Encoders (e.g., Cohere, BGE) to improve search precision.
* **Query Transformation:** Query decomposition, expansion, and routing.

### **2. Google Cloud Platform (GCP) Skills**

* **Identity & Access (IAM):** Managing Service Accounts, Roles, and Permissions.
* **Compute & Serverless:** Deploying apps on **Cloud Run** and **Cloud Functions**.
* **Storage:** Managing **Cloud Storage (GCS)** buckets, objects, and lifecycle policies.
* **AI Services:**
* **Vertex AI Gemini API:** Generating text and function calling.
* **Vertex AI Embeddings:** Generating text embeddings.
* **Vertex AI Vector Search:** Deploying and managing scalable vector indexes.
* **Vertex AI Workbench:** Managed Jupyter environments.


* **Databases:**
* **Cloud SQL (PostgreSQL):** For structured metadata and memory.
* **Memorystore (Redis):** For caching and session management.


* **Operations:** Using **Cloud Logging** and **Cloud Monitoring** for observability.

### **3. Development Frameworks & Libraries**

* **Orchestration:**
* **LangChain:** Chains, Prompts, Document Loaders, and LCEL.
* **LangGraph:** Building stateful, cyclic workflows (State machines, Nodes, Edges).


* **API Development:** **FastAPI** for creating REST endpoints and **Pydantic** for data validation.
* **Vector Databases:** **ChromaDB** (local/prototyping) and **Vertex AI Vector Search** (production).
* **Graph Databases:** **Neo4j** and **Cypher** query language.
* **Evaluation:** **RAGAS** framework for measuring faithfulness, relevancy, and recall.
* **Search Engines:** **Elasticsearch** for sparse/keyword retrieval.

### **4. Data Engineering for RAG**

* **Text Chunking:** Fixed-size, Recursive, Semantic, and format-specific (Markdown/HTML) splitting.
* **Metadata Engineering:** Extracting and injecting metadata (timestamps, authors) for filtering.
* **Ingestion Pipelines:** Building event-driven pipelines (e.g., GCS upload triggers processing).
* **Knowledge Graphs:** Entity Extraction (NER), Relationship Extraction, and Graph construction.

### **5. Advanced Agentic Skills**

* **Agent Patterns:** Implementing **ReAct** (Reason + Act) and Plan-and-Execute architectures.
* **Tool Use:** Creating custom tools (Calculator, SQL Query, Search) for LLMs.
* **Function Calling:** Defining tools and schemas for Gemini to execute.
* **Memory Management:** Implementing Short-term (Task), Episodic (History), and Semantic (Facts) memory.
* **Safety & Guardrails:** Implementing rate limiting, PII redaction (Cloud DLP), and prompt injection defense.

### **6. Production Engineering (MLOps)**

* **Evaluation Pipelines:** Creating "Golden Datasets" and running automated eval suites.
* **Optimization:** Hyperparameter tuning (chunk size, top-k retrieval) and A/B testing.
* **Caching:** Implementing semantic and query caching to reduce costs and latency.
* **Cost Management:** Tracking token usage and optimizing GCP resource costs.