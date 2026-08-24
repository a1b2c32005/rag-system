# AI-Powered RAG Document Assistant

Upload a PDF or TXT file, ask questions about it, and get answers grounded
strictly in that document — built to the spec: FastAPI backend, Sentence
Transformers embeddings, FAISS vector database, Ollama + Llama for
generation, and an HTML/CSS/JS frontend.

## Workflow

```
PDF / TXT Upload
      ↓
Text Extraction        (pypdf)
      ↓
Chunking                (sentence-window splitter, backend/rag_engine.py)
      ↓
Embeddings              (Sentence Transformers — all-MiniLM-L6-v2)
      ↓
Vector Database         (FAISS, in-memory index per document)
      ↓
User Question
      ↓
Similarity Search       (FAISS cosine similarity via normalized inner product)
      ↓
Relevant Chunks
      ↓
LLM                     (Ollama running Llama 3, locally)
      ↓
Answer                  (or "The information was not found in the document.")
```

## Project structure

```
rag-assistant/
├── backend/
│   ├── main.py            # FastAPI app: /upload, /ask, serves frontend
│   ├── rag_engine.py       # extraction, chunking, embeddings, FAISS, Ollama
│   └── requirements.txt
├── frontend/
│   ├── index.html          # upload UI + chat UI
│   ├── style.css
│   └── script.js           # calls the backend API
└── uploads/                 # uploaded files land here
```

## Setup

**1. Install Python dependencies**
```bash
cd backend
pip install -r requirements.txt
```

**2. Install and run Ollama** (handles the LLM step)
```bash
# Install from https://ollama.com, then:
ollama pull llama3
ollama serve            # runs on http://localhost:11434
```

**3. Run the backend**
```bash
cd backend
uvicorn main:app --reload
```

**4. Open the app**

Go to `http://localhost:8000` — the FastAPI server serves the frontend
directly, so there's no separate frontend server needed.

## How each requirement from the spec is met

| Requirement | Implementation |
|---|---|
| Upload PDF or TXT | `POST /upload` in `main.py`, validated by extension |
| Extract & process text | `extract_text()` in `rag_engine.py` (pypdf for PDF, plain read for TXT) |
| Split into chunks | `chunk_text()` — sentence-window chunking with overlap |
| Generate embeddings | `embed_texts()` using `sentence-transformers/all-MiniLM-L6-v2` |
| Store in vector database | `build_faiss_index()` — one FAISS `IndexFlatIP` per uploaded document |
| Ask questions | Chat UI in `frontend/`, `POST /ask` in `main.py` |
| Similarity search | `search()` — FAISS search over normalized embeddings (= cosine similarity) |
| Pass context to LLM | `_build_prompt()` builds a grounded prompt from retrieved chunks |
| LLM generates answer | `call_ollama()` — calls local Ollama server running Llama 3 |
| "Not found" fallback | System prompt explicitly instructs the model to say so; also handled if no chunks are retrieved |

## Notes for your demo video

- Show the upload box accepting a `.pdf` or `.txt` file and the chunk count
  returned.
- Ask a question that IS answerable from the document — show the grounded
  answer and the similarity scores of the sources used.
- Ask a question that is NOT covered by the document — show it correctly
  responding that the information wasn't found, instead of hallucinating.
- Briefly narrate the workflow diagram above while pointing at `rag_engine.py`.

## Customizing

- **Different embedding model**: change `EMBEDDING_MODEL_NAME` in
  `rag_engine.py` (e.g. `all-mpnet-base-v2` for higher quality, slower).
- **Different Ollama model**: change `OLLAMA_MODEL` (must match a model
  you've pulled with `ollama pull <name>`).
- **Chroma instead of FAISS**: swap `build_faiss_index()` / `search()` for
  a `chromadb.Client()` collection — the rest of the pipeline (chunking,
  embeddings, prompt building) stays identical.
- **Persisting documents across restarts**: `DOCUMENT_STORE` is in-memory
  only; save FAISS indices to disk (`faiss.write_index`) and reload them
  on startup if you need persistence.
