# ⚖️ CaseLayer AI — Indian Legal RAG Assistant

> An AI-powered legal assistant built for the Indian legal system. Ask legal questions in **English or Tamil**, upload case documents, and get structured, cited answers — all backed by Retrieval-Augmented Generation (RAG).

---

## 🚀 Features

- 🧠 **AI-Powered Legal Q&A** — Powered by Google Gemini or OpenAI GPT with RAG
- 📄 **Document Upload & Analysis** — Upload PDFs, DOCX, or TXT files for instant AI analysis
- 🔍 **Hybrid Semantic Search** — Combines dense embeddings + BM25 keyword search over a legal knowledge base
- 🗣️ **Voice Input** — Speak your query in English or Tamil; transcribed via Gemini or Whisper
- 🌐 **Multilingual Support** — Queries and responses in English and Tamil
- 📋 **Structured Legal Output** — Responses formatted under 10 legal headings (case summary, recommendations, evidence, etc.)
- ⚡ **Real-time Streaming** — WebSocket-based streaming for instant token-by-token responses
- 🗂️ **Session History** — Persistent multi-turn chat sessions
- 🔄 **Review Mode** — Deep case review insights alongside answers

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 19, Vite, Framer Motion, Lucide React |
| **Backend** | FastAPI, Python 3.10+ |
| **AI / LLM** | Google Gemini (`gemini-2.5-flash`) or OpenAI GPT-4o-mini |
| **Vector Store** | ChromaDB + FAISS |
| **Embeddings** | `sentence-transformers` (`all-MiniLM-L6-v2`) |
| **Search** | Hybrid: Semantic + BM25 (`rank_bm25`) |
| **Audio** | Gemini multimodal / OpenAI Whisper |

---

## 📁 Project Structure

```
rag_for_lawyer/
├── backend/
│   ├── main.py                  # FastAPI app & all API routes
│   ├── llm_engine.py            # LLM orchestration (Gemini / OpenAI)
│   ├── vector_store.py          # ChromaDB + FAISS hybrid search
│   ├── document_processor.py    # PDF/DOCX/TXT ingestion
│   ├── language_service.py      # Multilingual query handling (EN/TA)
│   ├── legal_knowledge.py       # Built-in Indian law knowledge base
│   ├── advocate_framework.py    # Structured legal intake & output
│   ├── session_store.py         # Chat session persistence
│   ├── config.py                # Settings via pydantic-settings
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── App.jsx              # Main app layout & routing
│   │   ├── ChatPanel.jsx        # Chat UI with voice & streaming
│   │   ├── UploadPanel.jsx      # Document upload UI
│   │   ├── StatsPanel.jsx       # Knowledge base stats
│   │   └── localization.js      # EN/TA UI translations
│   ├── index.html
│   └── package.json
├── setup.py                     # One-command backend setup
├── start.py                     # One-command app launcher
└── .gitignore
```

---

## ⚙️ Getting Started

### Prerequisites

- **Python** 3.10 or higher
- **Node.js** 18 or higher
- A **Google Gemini API key** (recommended) — [Get one free](https://aistudio.google.com/app/apikey)
- *(Optional)* An **OpenAI API key** for GPT-4o-mini / Whisper fallback

---

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/rag_for_lawyer.git
cd rag_for_lawyer
```

---

### 2. Run Setup (Automated)

```bash
python setup.py
```

This will:
- Create a Python virtual environment inside `backend/venv/`
- Install all Python dependencies from `requirements.txt`
- Copy `.env.example` → `.env` for you to fill in

---

### 3. Configure Environment Variables

Edit `backend/.env`:

```env
GOOGLE_API_KEY=your_google_gemini_api_key_here
OPENAI_API_KEY=your_openai_api_key_here      # optional fallback

LLM_PROVIDER=gemini                           # or "openai"
GEMINI_MODEL=gemini-2.5-flash
OPENAI_MODEL=gpt-4o-mini

CHROMA_PERSIST_DIR=./chroma_db
UPLOAD_DIR=./uploads
MAX_TOKENS=4096
TEMPERATURE=0.2
ENABLE_HYBRID_SEARCH=true
ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

> **Note:** The app runs in Knowledge Base Mode (template answers) if no API key is provided — no AI calls are made.

---

### 4. Start the Application

```bash
python start.py
```

This launches both the **backend** (FastAPI on port `8000`) and the **frontend** (Vite on port `5173`) simultaneously.

Or start them individually:

```bash
# Backend
cd backend
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS/Linux
python main.py

# Frontend (in a new terminal)
cd frontend
npm install
npm run dev
```

---

### 5. Open in Browser

```
http://localhost:5173
```

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | App info & feature flags |
| `GET` | `/health` | Health check + vector store stats |
| `POST` | `/chat` | Single-turn legal Q&A |
| `WS` | `/ws/chat` | Streaming real-time chat (WebSocket) |
| `GET` | `/chat/sessions` | List all chat sessions |
| `GET` | `/chat/history/{session_id}` | Get history for a session |
| `DELETE` | `/chat/history/{session_id}` | Clear a session |
| `POST` | `/voice/transcribe` | Transcribe audio to text |
| `POST` | `/documents/upload` | Upload & index a legal document |
| `POST` | `/documents/analyze` | Analyze a document with AI |
| `DELETE` | `/documents/{source_id}` | Remove an indexed document |
| `GET` | `/search` | Semantic search the knowledge base |
| `GET` | `/stats` | Knowledge base & session statistics |
| `GET` | `/categories` | List all legal categories |

Interactive API docs: `http://localhost:8000/docs`

---

## 🌍 Supported Languages

| Language | Query Input | AI Response | Voice Input |
|----------|------------|-------------|-------------|
| English | ✅ | ✅ | ✅ |
| Tamil | ✅ | ✅ | ✅ |

---

## 📦 Key Dependencies

### Backend
```
fastapi, uvicorn, langchain, langchain-google-genai,
google-generativeai, openai, chromadb, faiss-cpu,
sentence-transformers, rank_bm25, pypdf, python-docx,
pydantic, python-dotenv
```

### Frontend
```
react, vite, axios, framer-motion,
lucide-react, react-markdown, react-hot-toast
```

---

## 🔒 Security Notes

- **Never commit your `.env` file** — it is already listed in `.gitignore`
- Rotate your API keys if accidentally exposed
- Set `ALLOWED_ORIGINS` in `.env` to your production domain before deploying

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add my feature"`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgements

- [LangChain](https://langchain.com/) for the RAG orchestration framework
- [Google Gemini](https://deepmind.google/technologies/gemini/) for the LLM backbone
- [ChromaDB](https://www.trychroma.com/) for vector storage
- [IndicNLP / IndicLegalQA](https://huggingface.co/datasets) for the Indian legal dataset

---

<p align="center">Built with ❤️ for Indian Legal Tech</p>
"# CaseLayer-AI" 
