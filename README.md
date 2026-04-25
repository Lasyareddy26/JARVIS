# J.A.R.V.I.S.

**Just A Rather Very Intelligent System** — an AI-powered personal business assistant for tracking objectives, learnings, decisions, and reflections.

JARVIS acts as a thinking partner with memory: chat naturally about your work, and it auto-captures decisions, learnings, and goals; generates phased action plans; and surfaces patterns across your history.

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

---

## Features

| Module | What it does |
|--------|--------------|
| **Chat** | Conversational AI (Groq LLM) with full memory of past learnings, decisions, and objectives. Auto-captures structured data from natural language. |
| **Objectives** | Submit goals via text or file (PDF/DOCX). JARVIS generates a phased plan with weighted, checkable steps and tracks progress. |
| **Learnings** | Capture insights, mistakes, successes, patterns, tools, and process notes. Tagged, filterable, with built-in analytics. |
| **Decisions** | Log structured decisions: what, why, context, alternatives, expected outcome. |
| **Reflections** | AI-generated summaries that identify patterns across your data and offer grounded suggestions. |
| **Dashboard** | At-a-glance view of all modules with recent activity and progress. |
| **GuideBot** | Page-aware, multilingual onboarding helper (10 languages). |
| **Semantic Search** | Vector search across all entities using sentence-transformers (`all-MiniLM-L6-v2`). |

---

## Screenshots

| | |
|---|---|
| ![Chat](screenshots/01-chat.png) | ![Dashboard](screenshots/04-dashboard.png) |
| **Chat** — natural conversation with auto-capture | **Dashboard** — overview of your journey |
| ![Learnings](screenshots/05-learnings.png) | ![Decisions](screenshots/07-decisions.png) |
| **Learnings** — categorized knowledge base | **Decisions** — structured decision log |
| ![Reflections](screenshots/08-reflections.png) | ![Objectives](screenshots/09-objectives.png) |
| **Reflections** — AI pattern analysis | **Objectives** — goal tracking with AI plans |

---

## Architecture

```
┌─────────────────────────────────────────────┐
│  Frontend (React 18 + Vite)        :3000    │
└────────────────────┬────────────────────────┘
                     │ REST
┌────────────────────▼────────────────────────┐
│  Backend (FastAPI)                 :8000    │
│  ├─ Interface  — routes.py                  │
│  ├─ Application — use cases, event worker   │
│  ├─ Domain     — models, events             │
│  └─ Infra      — Groq, Postgres, Redis, ST  │
└──────────┬───────────────────────┬──────────┘
           │                       │
   ┌───────▼────────┐      ┌───────▼────────┐
   │  PostgreSQL    │      │  Redis Streams │
   │     :5432      │      │     :6379      │
   └────────────────┘      └────────────────┘
```

The backend follows hexagonal architecture: `domain` is pure business logic, `ports` define interfaces, and `infrastructure` holds adapters for Groq, PostgreSQL, Redis, and embeddings. Async ingestion uses Redis Streams — the API responds with `202 Accepted` and a worker generates plans in the background.

---

## Quick Start

**Prerequisites:** [Docker](https://docs.docker.com/get-docker/) and a [Groq API key](https://console.groq.com/) (free tier works).

```bash
git clone https://github.com/Lasyareddy26/JARVIS.git
cd JARVIS
cp .env.example .env          # then edit GROQ_API_KEY
docker compose up --build -d
```

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| Backend  | http://localhost:8000 |
| Postgres | localhost:5432 |
| Redis    | localhost:6379 |

Verify with `docker compose ps`.

---

## Local Development

**Backend**

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # edit GROQ_API_KEY
uvicorn backend.main:app --reload --port 8000
```

**Frontend**

```bash
cd frontend
npm install
npm run dev
```

You'll need PostgreSQL and Redis running locally, or point `POSTGRES_URL` / `REDIS_URL` at remote instances.

---

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/ingest/text` | Create objective from raw text |
| `POST` | `/api/v1/ingest/file` | Create objective from PDF/DOCX |
| `GET`  | `/api/v1/objectives` | List objectives |
| `GET`  | `/api/v1/objectives/{id}/status` | Check objective status |
| `POST` | `/api/v1/objectives/{id}/approve` | Approve generated plan |
| `PUT`  | `/api/v1/objectives/{id}/progress` | Update step progress |
| `POST` | `/api/v1/learnings` | Capture learning |
| `GET`  | `/api/v1/learnings` | List learnings |
| `POST` | `/api/v1/decisions` | Log decision |
| `GET`  | `/api/v1/decisions` | List decisions |
| `POST` | `/api/v1/reflections` | Generate reflection |
| `GET`  | `/api/v1/reflections` | List reflections |
| `POST` | `/api/v1/search` | Semantic search |
| `POST` | `/api/v1/chat` | Chat with JARVIS |
| `GET`  | `/api/v1/chat/sessions` | List chat sessions |
| `GET`  | `/api/v1/chat/sessions/{id}` | Get chat history |

Interactive OpenAPI docs at `http://localhost:8000/docs`.

---

## Configuration

| Variable | Required | Default |
|----------|----------|---------|
| `GROQ_API_KEY` | yes | — |
| `POSTGRES_URL` | no | `postgresql+asyncpg://postgres:postgres@localhost:5432/webthon` |
| `REDIS_URL` | no | `redis://localhost:6379/0` |
| `EMBEDDING_MODEL` | no | `all-MiniLM-L6-v2` |

---

## Project Structure

```
JARVIS/
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
├── backend/
│   ├── main.py                  # entry point
│   ├── config.py                # Pydantic settings
│   ├── domain/                  # models, events
│   ├── ports/                   # abstract interfaces
│   ├── infrastructure/          # Groq, Postgres, Redis, embeddings
│   ├── application/             # use cases + event worker
│   └── interface/routes.py      # REST endpoints
└── frontend/
    ├── package.json
    ├── vite.config.js
    └── src/
        ├── App.jsx
        ├── api.js
        ├── context/AppContext.jsx
        └── components/          # ChatView, DashboardView, etc.
```

---

## Tech Stack

**Backend** — FastAPI, SQLAlchemy (async), PostgreSQL 15, Redis 7, Groq, Sentence-Transformers, Pydantic
**Frontend** — React 18, Vite, Recharts, Lucide
**Infra** — Docker Compose

---

## License

[MIT](LICENSE)

---

Built by [Lasya Reddy](https://github.com/Lasyareddy26).
