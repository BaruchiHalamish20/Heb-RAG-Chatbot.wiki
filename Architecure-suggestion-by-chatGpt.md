# Architecture – Hebrew RAG Chatbot

## Overview

This system implements a Retrieval-Augmented Generation (RAG) chatbot optimized for Hebrew documents:

1. **Ingestion path**: documents → extraction → normalization → chunking → embeddings → vector DB
2. **Query path**: user question → embedding → vector search → context → LLM → Hebrew answer + citations

## Components

- **FastAPI API**
  - `/upload` – upload documents
  - `/chat` – chat endpoint (Hebrew)
- **Celery Worker**
  - Asynchronously processes ingestion:
    - Download file from storage
    - Extract text (PDF/DOCX/TXT)
    - Normalize & chunk (Hebrew-aware)
    - Embed chunks and store in vector DB
- **Vector Store**
  - Dev: Chroma (embedded)
  - Prod: Pinecone (configurable later)
- **Embeddings Service**
  - BAAI/bge-m3 or Jina embeddings (multilingual, good for Hebrew)
- **LLM Orchestrator**
  - RAG prompt creation (Hebrew system prompts)
  - Calls GPT-4o / Claude / Qwen / DictaLM (configurable)
- **Frontend**
  - Simple web chat UI
  - RTL support (`dir="rtl"`)

## Data Flow

### Ingestion

1. User uploads file via `/upload`.
2. File saved to `./data/files` or object storage.
3. Celery task `ingest_document_task` triggered.
4. Worker:
   - Uses `ingestion.py` to detect file type and extract text.
   - Normalizes UTF-8 and Hebrew text (optional diacritic stripping).
   - Splits into Hebrew-aware chunks.
   - Embeds chunks via `embeddings.py`.
   - Upserts into vector store via `vector_store.py`.

### Query / Answer

1. User sends Hebrew question to `/chat`.
2. RAG pipeline:
   - Embeds query.
   - Performs similarity search on vector store.
   - Builds Hebrew prompt with top-k chunks as context.
   - Calls LLM.
3. Response returned with:
   - Answer in Hebrew.
   - Cited documents & page information.

## Tech Choices Summary

- **Python** for ecosystem & flexibility
- **FastAPI** for modern async API
- **LangChain** for RAG composition
- **Chroma** for quick local dev
- **Celery + Redis** for async ingestion
- **Pluggable LLMs & embeddings** to support GPT-4o, Claude, Qwen, DictaLM.
