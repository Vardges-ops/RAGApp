# RAG PDF App

Simple Retrieval-Augmented Generation (RAG) application built with:

- FastAPI
- Inngest (event-driven workflows)
- Qdrant (vector database)
- OpenAI (embeddings + LLM)

The app allows you to:
1. Ingest a PDF
2. Chunk and embed its content
3. Store vectors in Qdrant
4. Ask questions against the stored document

---

## Architecture Overview

PDF → Chunking → Embeddings → Qdrant  
Question → Embed → Vector Search → Context → LLM → Answer

---

## Requirements

- Python 3.10+
- Qdrant running locally (`http://localhost:6333`)
- OpenAI API key

---

## Setup

### 1. Install dependencies

```bash
uv sync