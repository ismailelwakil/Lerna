# Lerna Monorepo Architecture & Consolidation Notes

## Consolidation Strategy

Three independent repositories were consolidated into `ismailelwakil/Lerna` while keeping every module self-contained (zero breakage to relative Python/TypeScript imports, lockfiles, pytest configs, or Dockerfiles):

| Source Repository | Monorepo Path | History Handling |
|---|---|---|
| `ismailelwakil/Lerna` | `apps/core/` | Moved via `git mv` to preserve full blame/rename history. Local backup branch `backup-pre-monorepo` retained at pre-consolidation commit `216ca29`. |
| `ismailelwakil/Lerna-assignmentAssessment` | `services/assignment-assessment/` | Imported cleanly (excluding `.git/`). |
| `ismailelwakil/LernaVoice` | `services/voice/` | Imported cleanly (excluding `.git/`). |

## Module Boundaries

### `apps/core/` — Academic OS (Core Platform)
- `api/` resolves `ai-service/` dynamically via `Path(__file__).resolve().parent.parent / "ai-service"`, so moving the repository root to `apps/core/` preserves all runtime paths.
- `frontend/` is a standalone React 19 + TypeScript + Vite SPA with its own `package.json`, `package-lock.json`, `Dockerfile`, and `nginx.conf`.
- Deploy on Railway/Docker with root directory set to `apps/core`.

### `services/assignment-assessment/` — Assessment & Grading Service
- Standalone FastAPI API (`:8002`) and Streamlit UI (`:8501`) with SQLAlchemy persistence (`sqlite` default, configurable via `ASSESS_DB_URL`).
- Optional Qdrant vector store (`QDRANT_URL`, `QDRANT_API_KEY`) with deterministic keyword fallback.
- Deploy with root directory set to `services/assignment-assessment`.

### `services/voice/` — Real-Time Multilingual Voice Tutor
- Standalone FastAPI + WebSocket streaming service (`:8080`) with provider routing & failover (Gemini Live / TTS, OpenRouter, ElevenLabs, Azure Speech, Deepgram, Fish Audio, plus offline mock providers for testing).
- Supports integrating with `apps/core` via:
  - **HTTP mode** (`LERNA_INTEGRATION_MODE=http`): set `LERNA_BACKEND_URL` to the deployed `apps/core/api` URL.
  - **In-process mode** (`LERNA_INTEGRATION_MODE=inprocess`): set `LERNA_AI_SERVICE_PATH` to `../../apps/core/ai-service` (relative to `services/voice/`).
- Stateful in-process sessions: run with `--workers 1` and scale horizontally with sticky sessions.

## Security & Secrets Audit Summary

All three repositories were scanned across **both working trees and full git commit histories** (every reachable blob) for API keys (OpenAI, Anthropic, Google/Gemini, HuggingFace, ElevenLabs, Groq, OpenRouter, Langfuse, Supabase, AWS, GitHub, Slack, Stripe), JWTs, private keys, database URIs with credentials, `.env` files, certificates, and high-entropy secrets.

### Result
- **Live credentials found:** `0` across all three repositories.
- **Committed `.env` / private key / credential JSON files found:** `0`.
- **Runtime artifact removed:** `data/chroma/chroma.sqlite3` (188 KB empty ChromaDB SQLite file with schema only — zero user records or secrets) was removed from the tracked working tree and blocked by the unified root `.gitignore`.
- **Environment templates:** All five `.env.example` files were verified to contain placeholder values and documentation comments only.
