# Course Syllabus: Practical AI Engineering

**Target Audience:** Software developers and technical professionals transitioning into AI engineering.  
**Prerequisites:** Proficiency in Python, familiarity with REST APIs, and basic understanding of Git.  
**Course Duration:** 8 Modules (Self-paced or 8-week format).

---

### Module 1: Foundations of AI Engineering & Model APIs
* **Learning Objectives:**  
  * Understand the modern AI Engineering stack and how it differs from traditional ML.
  * Interact programmatically with frontier models using REST APIs and SDKs.
  * Guarantee deterministic, schema-validated JSON outputs from non-deterministic LLMs.
* **Key Topics:**
  * Anatomy of an LLM: Context windows, tokens, temperature, and sampling parameters.
  * Setting up API clients (OpenAI, Anthropic, open-weight via Ollama/Together).
  * Prompt design fundamentals: System prompts, few-shot prompting, and role-playing.
  * Structured outputs using Pydantic, Instructor, and native JSON modes.
* **Practical Exercise:**  
  Write a Python script that takes unstructured meeting transcripts and extracts action items, dates, and assignees into a strictly validated Pydantic schema with automated retries on validation failure.

---

### Module 2: Vector Embeddings & Semantic Search
* **Learning Objectives:**  
  * Convert natural language into dense vector representations.
  * Choose and configure appropriate distance metrics for similarity matching.
  * Deploy and query an embedded vector database.
* **Key Topics:**
  * How embeddings work (dimensional spaces, semantic proximity).
  * Distance metrics: Cosine similarity, Euclidean distance, and Dot product.
  * Vector databases: Architecture, indexing algorithms (HNSW, IVF), and local vs. managed stores (Chroma, Qdrant, Pinecone).
* **Practical Exercise:**  
  Build a local semantic search engine over a dataset of 500 product descriptions using ChromaDB and an open-source embedding model (`text-embedding-3-small` or Hugging Face equivalent).

---

### Module 3: Fundamentals of Retrieval-Augmented Generation (RAG)
* **Learning Objectives:**  
  * Construct an end-to-end naive RAG pipeline from ingestion to generation.
  * Implement document parsing, chunking strategies, and metadata tagging.
  * Mitigate hallucinations by grounding responses in retrieved source documents.
* **Key Topics:**
  * The RAG lifecycle: Ingest $\rightarrow$ Chunk $\rightarrow$ Embed $\rightarrow$ Store $\rightarrow$ Retrieve $\rightarrow$ Generate.
  * Text splitting techniques: Fixed-size, character, semantic, and recursive chunking.
  * Source attribution: Citations and passing source metadata to the prompt template.
* **Practical Exercise:**  
  Create a "Chat with your Markdown Documentation" CLI tool that ingests a software documentation folder, chunks the files, queries the vector store, and generates grounded answers citing the exact file names.

---

### Module 4: Advanced Retrieval and Search Optimization
* **Learning Objectives:**  
  * Overcome failure modes of naive RAG (irrelevant context, lost in the middle).
  * Combine lexical (keyword) and semantic search using hybrid retrieval.
  * Implement two-stage retrieval using cross-encoder re-ranking.
* **Key Topics:**
  * Hybrid search: Combining BM25 with dense vector search (Reciprocal Rank Fusion).
  * Re-ranking retrieved chunks using Cohere Rerank or FlashRank.
  * Context optimization: Sentence-window retrieval and parent-document retrieval.
  * Query transformation: Multi-query expansion and HyDE (Hypothetical Document Embeddings).
* **Practical Exercise:**  
  Upgrade the Module 3 pipeline into a two-stage retrieval system: retrieve top-20 candidates using hybrid search, re-rank them down to the top-3 using a cross-encoder, and measure retrieval accuracy improvements.

---

### Module 5: Function Calling & Tool Integration
* **Learning Objectives:**  
  * Enable LLMs to safely interact with external systems, APIs, and databases.
  * Define and maintain OpenAPI/JSON schemas for tool execution.
  * Handle edge cases, invalid tool arguments, and sequential tool invocation.
* **Key Topics:**
  * Native tool-use/function calling protocols.
  * Defining tools with JSON Schema and Pydantic models.
  * Building execution loops: Model calls tool $\rightarrow$ Code executes tool $\rightarrow$ Result sent back to model.
  * Security risks: SQL injection, unauthorized API execution, and Sandboxing.
* **Practical Exercise:**  
  Build a financial data assistant that can call a live currency conversion API and query a local SQLite database to answer queries like: *"What were our top 3 expenses last week, converted to EUR?"*

---

### Module 6: Building Multi-Step AI Agents
* **Learning Objectives:**  
  * Design autonomous workflows capable of multi-step reasoning and planning.
  * Implement state management, memory persistence, and loops.
  * Control non-deterministic agent loops to prevent infinite execution and high costs.
* **Key Topics:**
  * Agent architectures: ReAct (Reason + Act), Plan-and-Solve, and Reflexion.
  * Memory types: Short-term (scratchpad), conversation history, and long-term memory.
  * Orchestration frameworks: StateGraph concepts (LangGraph) vs. lightweight custom state machines.
  * Human-in-the-loop (HITL) checkpoints for sensitive actions.
* **Practical Exercise:**  
  Build a research agent that receives a topic, breaks it down into 3 targeted web searches, scrapes and evaluates the search results, and compiles a comprehensive executive summary with human approval before saving the final file.

---

### Module 7: Evaluation, Testing, and Benchmarking (EvalOps)
* **Learning Objectives:**  
  * Shift from "vibe-based" testing to quantitative, automated evaluations.
  * Implement LLM-as-a-Judge pipelines with strict grading criteria.
  * Benchmark RAG applications using industry-standard metric frameworks.
* **Key Topics:**
  * Unit testing LLM applications: Deterministic assertions vs. probabilistic assertions.
  * Core RAG metrics: Faithfulness, Answer Relevancy, Context Precision, and Context Recall.
  * Frameworks: Ragas, DeepEval, and prompt foo.
  * Generating synthetic test datasets from production documents.
* **Practical Exercise:**  
  Construct an automated evaluation test suite with DeepEval or Ragas that runs against your RAG pipeline, generating a report assessing context precision and hallucination rates across 20 synthetic test cases.

---

### Module 8: Production Engineering, Guardrails & Observability
* **Learning Objectives:**  
  * Deploy, monitor, and trace production LLM applications.
  * Implement safety guardrails to prevent prompt injections, toxic outputs, and PII leakage.
  * Optimize latency and cost using streaming, batching, and semantic caching.
* **Key Topics:**
  * Observability and Tracing: Capturing inputs, outputs, tokens, and latency with OpenTelemetry and tools like Langfuse or Arize Phoenix.
  * Guardrails: Input validation, regex/heuristic filters, and moderation models (e.g., Llama Guard, NeMo Guardrails).
  * Latency optimization: Server-Sent Events (SSE) streaming, async execution, and prompt caching.
  * Cost tracking and budgeting at the user/organization level.
* **Practical Exercise:**  
  Take the application built throughout the course, wrap it in a FastAPI service with SSE streaming, integrate Langfuse for end-to-end tracing, and add an input validation guardrail that blocks prompt injection attacks and redacts emails and credit card numbers.
