# 📚 Explainable RAG-Based Research Assistant

An AI-powered research assistant that answers questions and summarizes academic papers using Retrieval-Augmented Generation (RAG). Built with LangChain, FAISS, and Groq API (LLaMA-3.3-70B), with a focus on cited, explainable responses.

---

## 🚀 Features

- **Multi-document QA** — Upload multiple research papers and ask questions across all of them
- **Cited Responses** — Every answer includes source chunks so you know exactly where the answer came from
- **Embedding Cache** — Persistent MD5-based cache avoids re-embedding already processed documents
- **TTL Retrieval Cache** — Speeds up repeated queries using time-based caching
- **Rate Limit Handling** — Exponential backoff and automatic model fallback (70B → 8B) under API pressure
- **Modular Architecture** — Separate RAG, auth, analytics, and UI layers for clean code organization
- **Streamlit Frontend** — Simple, clean web interface for uploading papers and querying

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Language | Python |
| RAG Framework | LangChain |
| Vector Store | FAISS |
| Embeddings | all-MiniLM-L6-v2 (sentence-transformers) |
| LLM | LLaMA-3.3-70B via Groq API |
| Frontend | Streamlit |
| Database | MongoDB (user auth) |

---

## 📁 Project Structure

```
rag-research-assistant/
├── rag/
│   ├── embedder.py        # Embedding + FAISS index with caching
│   ├── llm_chain.py       # LLM chain with rate limiting + fallback
│   └── chunker.py         # Document chunking pipeline
├── auth/
│   └── auth_manager.py    # MongoDB-based user management
├── analytics/
│   └── tracker.py         # Query and session tracking
├── validation_utils/
│   └── citation_detector.py  # Source citation extraction
├── ui/
│   └── streamlit_app.py   # Frontend interface
└── requirements.txt
```

---

## ⚙️ Setup & Installation

**1. Clone the repository**
```bash
git clone https://github.com/Suman-um/rag-research-assistant.git
cd rag-research-assistant
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Set environment variables**

Create a `.env` file in the root directory:
```
GROQ_API_KEY=your_groq_api_key
MONGODB_URI=your_mongodb_connection_string
```

**4. Run the app**
```bash
streamlit run ui/streamlit_app.py
```

---

## 💡 How It Works

1. Upload research papers (PDF format)
2. Documents are chunked and embedded using `all-MiniLM-L6-v2`
3. Embeddings are stored in a FAISS vector index
4. On query, relevant chunks are retrieved and passed to LLaMA-3.3-70B
5. Response is returned with cited source chunks for explainability

---

## 📊 Key Design Decisions

- **Chunk size: 1000 chars, overlap: 200** — tuned for research paper structure to preserve context across section boundaries
- **MD5 embedding cache** — avoids redundant API calls for already-processed documents
- **Model fallback** — automatically switches from 70B to 8B model under rate pressure to maintain availability

---

## 🔑 Requirements

- Python 3.9+
- Groq API key (free at console.groq.com)
- MongoDB Atlas URI (optional — for auth features)

---
