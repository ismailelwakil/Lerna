# Lerna Monorepo

**Lerna** is an AI-powered personalized learning, evidence-based assessment, and real-time multilingual voice tutoring platform — consolidated into a single, self-contained, security-audited monorepo.

Each application and service retains its own dependencies, lockfiles, configuration templates, tests, and Dockerfiles so every module can be developed, tested, and deployed independently.

---

## Architecture Overview

```mermaid
flowchart LR
    Student["Student / Instructor"]
    Web["apps/core/frontend<br/>React 19 + TypeScript + Vite"]
    CoreAPI["apps/core/api<br/>FastAPI Facade (:8000)"]
    AI["apps/core/ai-service<br/>Academic OS AI / RAG / Plany"]
    Assess["services/assignment-assessment<br/>FastAPI (:8002) + Streamlit (:8501)"]
    Voice["services/voice<br/>FastAPI / WebSocket (:8080)"]
    Providers["External AI & Cloud Providers<br/>(Gemini, OpenRouter, Groq, ElevenLabs,<br/>Azure Speech, Deepgram, Qdrant, MongoDB)"]

    Student --> Web
    Student --> Voice
    Student --> Assess
    Web --> CoreAPI
    CoreAPI --> AI
    Voice -.->|"HTTP or in-process adapter"| CoreAPI
    Voice -.-> AI
    CoreAPI --> Providers
    Assess --> Providers
    Voice --> Providers
```

---

## Repository Layout

```text
Lerna/
├── README.md                              # Executive monorepo guide (this file)
├── .gitignore                             # Unified security-first ignore rules
├── apps/
│   └── core/                              # Core platform (Academic OS)
│       ├── api/                           # FastAPI integration facade & OpenAPI contract
│       ├── ai-service/                    # Python AI/RAG/personalization engine & Plany/Sanad prompts
│       ├── frontend/                      # React 19 + TypeScript + Vite SPA
│       ├── docs/                          # Architecture, API contracts & deployment guides
│       ├── Dockerfile                     # Production container (Railway-compatible)
│       ├── railway.json / nixpacks.toml   # Deployment manifests
│       ├── requirements.txt               # Core Python dependencies
│       └── .env.example                   # Environment template (no secrets)
├── services/
│   ├── assignment-assessment/             # Evidence-based Assessment & Grading service
│   │   ├── app/                           # FastAPI backend, SQLAlchemy models, AI grading engine
│   │   ├── ui/                            # Instructor & student Streamlit views
│   │   ├── tests/                         # Automated module tests
│   │   ├── deploy/                        # systemd & Nginx configs
│   │   ├── Dockerfile / docker-compose.yml
│   │   ├── requirements.txt
│   │   └── .env.example
│   └── voice/                             # Real-time Multilingual Voice Tutor service
│       ├── app/                           # FastAPI + WebSocket streaming tutor & provider router
│       ├── streamlit_app/                 # Interactive demo UI
│       ├── demo-data/                     # Synthetic demo learner profile
│       ├── deploy/                        # Docker Compose, Nginx & integration clients
│       ├── docs/                          # WebSocket protocol, providers, failover & language docs
│       ├── tests/                         # Unit, integration, WS, provider & multilingual tests
│       ├── tools/                         # Verification & benchmarking scripts
│       ├── Dockerfile / docker-compose.yml
│       ├── requirements.txt
│       └── .env.example
└── docs/
    └── MONOREPO_ARCHITECTURE.md           # Monorepo boundaries, integration notes & security audit
```

---

## Modules at a Glance

| Module | Path | Stack | Default Ports | Purpose |
|---|---|---|---|---|
| **Core Platform** | [`apps/core`](apps/core/README.md) | FastAPI, Python 3.12, ChromaDB, React 19, TypeScript, Vite | API `:8000`, Web (Vite dev / Nginx) | Academic OS RAG tutoring engine, learner profile, study tools, spaced repetition, Plany/Sanad coaching, and web SPA |
| **Assignment & Assessment** | [`services/assignment-assessment`](services/assignment-assessment/README.md) | FastAPI, SQLAlchemy, Streamlit, Qdrant (optional) | API `:8002`, UI `:8501` | Evidence-grounded quiz/exam/assignment builder, rubric grading, confidence & review flags, instructor overrides, weakness tracking |
| **Voice Tutor** | [`services/voice`](services/voice/README.md) | FastAPI, WebSockets, Python 3.12, Motor/MongoDB (optional) | `:8080` | Real-time bidirectional PCM16 voice tutoring, barge-in, smart checkpoint/resume, 10 languages (incl. Arabic MSA), multi-vendor failover |

---

## Quick Start

Every module is isolated — run commands from inside that module's directory. Always copy `.env.example` to `.env` locally and never commit real credentials.

### 1. Core Platform (`apps/core`)

**Backend API + AI Engine:**
```bash
cd apps/core
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn api.main:app --host 0.0.0.0 --port 8000 --reload
```

**Frontend SPA:**
```bash
cd apps/core/frontend
npm install
cp .env.example .env
npm run dev
```

### 2. Assignment & Assessment (`services/assignment-assessment`)

**Local:**
```bash
cd services/assignment-assessment
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.api:app --host 0.0.0.0 --port 8002 --reload
# In a second terminal:
streamlit run streamlit_app.py --server.port 8501
```

**Docker Compose:**
```bash
cd services/assignment-assessment
cp .env.example .env
docker compose up -d --build
```

### 3. Voice Tutor (`services/voice`)

**Local:**
```bash
cd services/voice
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --host 0.0.0.0 --port 8080 --reload
```

**Docker Compose:**
```bash
cd services/voice
cp .env.example .env
docker compose up -d --build
```

> **Note:** Voice sessions are stateful and live in-process. Keep `--workers 1` and scale horizontally with sticky sessions.

---

## Security & Secrets Policy

- **Zero secrets in Git:** Real `.env` files, private keys (`*.pem`, `*.key`), service-account JSONs, and local SQLite/vector DB binaries are blocked by the root [`.gitignore`](.gitignore).
- **Environment templates only:** Configure each service via its own `.env.example`:
  - [`apps/core/.env.example`](apps/core/.env.example)
  - [`apps/core/ai-service/.env.example`](apps/core/ai-service/.env.example)
  - [`apps/core/frontend/.env.example`](apps/core/frontend/.env.example)
  - [`services/assignment-assessment/.env.example`](services/assignment-assessment/.env.example)
  - [`services/voice/.env.example`](services/voice/.env.example)
- **Pre-consolidation audit:** All three source repositories (working trees and full git histories) were scanned prior to consolidation. Zero live credentials were present; the empty committed vector-database artifact (`data/chroma/chroma.sqlite3`) was removed from the tracked tree. See [`docs/MONOREPO_ARCHITECTURE.md`](docs/MONOREPO_ARCHITECTURE.md) for details.

---

## Documentation Index

- **Monorepo Architecture & Audit:** [`docs/MONOREPO_ARCHITECTURE.md`](docs/MONOREPO_ARCHITECTURE.md)
- **Core Platform Docs:** [`apps/core/docs/ARCHITECTURE.md`](apps/core/docs/ARCHITECTURE.md) · [`apps/core/docs/API_CONTRACT.md`](apps/core/docs/API_CONTRACT.md) · [`apps/core/docs/RAILWAY_DEPLOY.md`](apps/core/docs/RAILWAY_DEPLOY.md)
- **Assignment & Assessment Docs:** [`services/assignment-assessment/README.md`](services/assignment-assessment/README.md) · [`services/assignment-assessment/DEPLOYMENT.md`](services/assignment-assessment/DEPLOYMENT.md) · [`services/assignment-assessment/INTEGRATION.md`](services/assignment-assessment/INTEGRATION.md)
- **Voice Tutor Docs:** [`services/voice/docs/API.md`](services/voice/docs/API.md) · [`services/voice/docs/WEBSOCKET_PROTOCOL.md`](services/voice/docs/WEBSOCKET_PROTOCOL.md) · [`services/voice/docs/PROVIDERS.md`](services/voice/docs/PROVIDERS.md) · [`services/voice/docs/DEPLOYMENT.md`](services/voice/docs/DEPLOYMENT.md)
