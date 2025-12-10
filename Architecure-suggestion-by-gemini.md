# 📄 Hebrew RAG Chatbot: Technical Architecture and Implementation Plan

**Role:** Senior AI Solutions Architect
**Project:** Retrieval-Augmented Generation (RAG) Chatbot for Large Hebrew Document Corpus (PDF, DOCX, TXT)

---

## 1. 🎯 Tech Stack Selection

The following stack is optimized for high proficiency in the Hebrew language, reliable Right-to-Left (RTL) handling, and production-grade scalability.

| Component | Recommendation | Rationale for Hebrew RAG |
| :--- | :--- | :--- |
| **Programming Language** | **Python** | Industry standard for AI/ML; extensive ecosystem of RAG-focused libraries. |
| **RAG Framework** | **LangChain** | Provides excellent abstraction and chaining capabilities for all pipeline components. |
| **Document Parsing** | **Unstructured.io** or **LlamaParse** | Essential for robustly handling complex PDFs and DOCX, preserving structural integrity (headers, tables) crucial for accurate Hebrew text extraction. |
| **Embedding Model** | **Sentence-BERT Multilingual Models** (e.g., `paraphrase-multilingual-mpnet-base-v2`) | Cost-effective, high-performance semantic search baseline. Multilingual support is key for potential cross-lingual queries. |
| **Vector Database (DB)** | **Pinecone** or **Weaviate** | **Pinecone** for cloud-native scalability. **Weaviate** is highly recommended for its native **Hybrid Search** capability (Vector + BM25), which is effective for capturing keyword matches in Hebrew. |
| **Large Language Model (LLM)** | **GPT-4o** or **Claude 3.5 Sonnet** | Best-in-class commercial models with high demonstrated proficiency, reasoning, and fluent generation in Hebrew. |

---

## 2. ⚙️ Data Processing Pipeline for Hebrew

Handling Hebrew requires explicit attention to RTL flow, UTF-8 encoding, and context-preserving chunking.

### 2.1. Text Extraction & Pre-processing (RTL/UTF-8 Handling)

* **Encoding:** Strict use of **UTF-8** encoding across all document reading and processing steps.
* **Tool Usage:** Use **Unstructured.io** to extract text and metadata, ensuring it preserves the internal RTL reading order.
* **Normalization:** Strip inconsistent Niqqud/vowel markings (if present) and normalize punctuation.

### 2.2. Chunking Strategy

* **Strategy:** **Recursive Character Splitting** is preferred to maintain semantic coherence by respecting document structure.
* **Hebrew-Aware Separators:** The sequence of separators is crucial for the Hebrew context:
    1.  `"\n\n"` (Paragraph break)
    2.  `"\n"` (Line break)
    3.  `\.` (Period)
    4.  `\u05c3` (Soph Pasuq - for older texts)
    5.  `\?` (Question Mark)
    6.  `" "` (Space - word delimiter, lowest priority)
* **Parameters:**
    * **Chunk Size:** 512 tokens.
    * **Overlap:** 50-100 tokens (to ensure contextual overlap across split boundaries).

### 2.3. Embedding Function (Python Code Snippet)

This function establishes the mechanism for converting Hebrew text into high-dimensional vectors.

```python
from langchain.embeddings import HuggingFaceEmbeddings
import torch

# A strong baseline multilingual model on HuggingFace
HEBREW_EMBEDDING_MODEL = "paraphrase-multilingual-mpnet-base-v2"

def get_hebrew_embeddings(model_name: str = HEBREW_EMBEDDING_MODEL):
    """Initializes a multilingual embedding model for the Hebrew RAG pipeline."""
    # Check for CUDA availability for faster processing
    device = "cuda" if torch.cuda.is_available() else "cpu"
    
    try:
        embeddings = HuggingFaceEmbeddings(
            model_name=model_name,
            model_kwargs={'device': device},
            encode_kwargs={'show_progress_bar': False, 'batch_size': 32}
        )
        print(f"✅ Loaded Embedding Model: {model_name} on {device}")
        return embeddings
    except Exception as e:
        print(f"❌ Error loading embeddings: {e}")
        raise
```
## 3. 🏗️ System Architecture

The architecture is split into two asynchronous pipelines: Ingestion and Query.


### 3.1. Ingestion Pipeline (Asynchronous)

1.  **Document Source:** New documents placed in a secured cloud storage bucket.
2.  **Parsing:** Document is processed by Unstructured.io $\rightarrow$ Hebrew-aware Pre-processing $\rightarrow$ **Chunking**.
3.  **Embedding:** The `get_hebrew_embeddings` function converts each chunk into a vector.
4.  **Storage:** The vector, original text chunk, and rich metadata are indexed in the **Vector DB** (Pinecone/Weaviate).

### 3.2. Retrieval & Generation Service (Synchronous)

1.  **User Query:** User submits a Hebrew query via the chatbot UI/API.
2.  **Query Embedding:** The query is embedded using the same multilingual embedding model.
3.  **Retrieval:** A search is executed in the **Vector DB**.
    * **Best Practice:** Employ **Hybrid Search** (vector similarity + BM25 keyword matching) to maximize retrieval accuracy.
4.  **Reranking:** The top retrieved chunks are passed to a highly accurate **Reranker** (e.g., Cohere Rerank) to select the optimal top $K$ context chunks.
5.  **Prompt Construction:** The user's original Hebrew query and the top $K$ verified context chunks are inserted into a final RAG prompt template.
6.  **LLM Generation:** The complete prompt is sent to the **GPT-4o/Claude 3.5** LLM. The system prompt mandates answering strictly based on the provided Hebrew context and responding in fluent Hebrew.
7.  **Response:** The LLM's generated answer, with source citations, is streamed back to the user.

---

## 4. 🚀 Implementation Roadmap

A phased approach ensures early validation and focused optimization on Hebrew-specific challenges.

### Phase 1: Minimum Viable Product (MVP) (2-4 Weeks)

| Step | Goal | Key Tasks |
| :--- | :--- | :--- |
| 1. Core Setup | Establish Python environment and local persistence. | Install LangChain, Unstructured.io. Use **ChromaDB** for initial, local vector storage. |
| 2. Ingestion Script | Validate text extraction and chunking for Hebrew. | Develop script using Unstructured.io. Implement the custom, Hebrew-aware RecursiveCharacterTextSplitter. Index a small sample set. |
| 3. Basic RAG Chain | Validate the end-to-end flow with a commercial LLM. | Implement the `get_hebrew_embeddings` function. Build a LangChain RetrievalQA chain using ChromaDB and a GPT-4o API call with a strict Hebrew system prompt. |
| 4. Testing | Confirm fluency and accuracy on simple queries. | Manually test 10 core Hebrew queries to verify RTL text handling and accurate generation. |

### Phase 2: Production Readiness & Optimization (4-6 Weeks)

| Step | Goal | Key Tasks |
| :--- | :--- | :--- |
| 1. Scalable Vector Store | Migrate to a cloud-native, scalable database. | Migrate the ChromaDB index to **Pinecone** or **Weaviate**. |
| 2. Advanced Retrieval | Improve retrieval precision using best practices. | Integrate **Hybrid Search**. Integrate the **Reranker Model** (e.g., Cohere) into the retrieval step. |
| 3. Continuous Evaluation | Establish measurable performance benchmarks. | Define a comprehensive Hebrew Q/A evaluation dataset. Implement automated testing using RAGAS for key metrics. |
| 4. Deployment | Deploy the system as a scalable service. | Containerize the RAG service (FastAPI/Docker). Implement a front-end UI. |
