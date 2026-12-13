# RAG Chat Backend

A Django REST Framework backend for a retrieval-backed chatbot: JWT authentication, persisted chat sessions and a FAISS retrieval layer behind a single chat endpoint.

## Architecture

```
POST /api/chat  (JWT required)
   │
   ├─ store user message ──► ChatSession / ChatMessage (PostgreSQL)
   │
   ├─ run_rag(query)
   │     embed (all-MiniLM-L6-v2, 384-d) ──► FAISS IndexFlatL2 search (k = 3) ──► generate_answer
   │
   └─ store assistant reply ──► return {"response": ...}
```

| Module | Responsibility |
|---|---|
| `embeddings.py` | Sentence-Transformers query embeddings |
| `retriever.py` | FAISS index, document store, top-k search |
| `generator.py` | Answer generation step (currently returns the best-matching passage; designed to be swapped for an LLM call) |
| `pipeline.py` | Embed → retrieve → generate |
| `models.py` | `ChatSession`, `ChatMessage` |
| `views.py` | Authenticated `ChatView` |

## Tech stack

Django 5 · Django REST Framework · SimpleJWT · PostgreSQL (Supabase-compatible) · FAISS · Sentence-Transformers · Gunicorn

## Run locally

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Roadmap

- LLM generation step with retrieved context
- Document upload endpoint and persistent index
- Streaming responses

## Author

Built by [Asifuzzaman Arko](https://github.com/Arko3910)
