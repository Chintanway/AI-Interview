# Interview Copilot AI

Interview preparation app: resume-aware practice answers, permitted live transcription, coding assistance and mock interviews. See `../task.md` for the full spec.

**Status: Phases 1–6 complete (Foundation, Resume intelligence, AI engine, Speech engine, Interview features, Production hardening).** Working: registration/login with JWT, user profile, PostgreSQL schema + Alembic migration (pgvector enabled), React dashboard, Electron shell, Docker setup. Phase 2 adds PDF/DOCX parsing, encrypted file storage, chunking, embeddings and retrieval. Phase 3 adds the multi-provider LLM service, prompts, question classifier, streaming answers and settings. Phase 4 adds consent-gated microphone transcription over WebSocket with VAD and live question detection. Phase 5 adds the coding/SQL/DSA/system-design assistant, mock interviews with scoring, analytics and session history. Phase 6 adds config validation, security headers, Redis rate limiting, account deletion, Postgres integration tests, CI, full-stack Docker and a Windows installer.

## Layout

```
backend/   FastAPI app (api, core, models, schemas, repositories, services/*)
frontend/  React + TS + Tailwind + Zustand, Electron shell in electron/
infrastructure/docker/   Dockerfiles
```

## Prerequisites

Python 3.11+ (3.12 used), Node 20+, Docker.

## Run locally

```powershell
# 1. env (generate a JWT secret)
copy .env.example .env      # then set JWT_SECRET (>= 32 chars)

# 2. Postgres (pgvector) + Redis
docker compose up -d db redis

# 3. backend
cd backend
py -3.12 -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\alembic upgrade head
.venv\Scripts\uvicorn app.main:app --reload --port 8000

# 4. frontend (new terminal)
cd frontend
npm install
npm run dev                  # http://localhost:5173 (proxies /api to :8000)
```

Interactive API docs: http://localhost:8000/docs

## Tests

```powershell
cd backend;  .venv\Scripts\python -m pytest     # auth, validation, rate limit (SQLite in-memory)
cd frontend; npm test                           # login form behaviour
```

## Desktop (Windows)

```powershell
cd frontend
npm run electron:dev      # with `npm run dev` running
npm run electron:build    # NSIS installer -> frontend/release/Interview Copilot AI Setup <version>.exe
```
The app talks to `http://localhost:8000` by default. Point it elsewhere with the `COPILOT_API_URL`
environment variable or `{"apiUrl": "https://..."}` in `%APPDATA%\Interview Copilot AI\config.json`.
The installer is **unsigned** (Windows SmartScreen will warn) and uses the default Electron icon.
Add a code-signing certificate and an icon before distributing it.

## Full stack in Docker

```powershell
copy .env.example .env     # then set JWT_SECRET, FILE_ENCRYPTION_KEY and at least one LLM key
docker compose up -d --build
```
Web UI: http://localhost:8080 (nginx serves the SPA and proxies `/api` and `/ws` to the backend).
Compose runs db (pgvector), redis, backend (non-root, migrates on start, healthcheck) and frontend.
For development, `docker compose up -d db redis` and run backend/frontend locally.

## Providers

LLM: OpenAI, **Groq** (`GROQ_API_KEY` or `GROQ_KEY`, default model `openai/gpt-oss-20b`), Gemini, Anthropic.
Speech: Deepgram (streaming), OpenAI Whisper, Groq Whisper (`whisper-large-v3-turbo`). Embeddings need `OPENAI_API_KEY`; without it search is keyword-only (Groq has no embeddings API).
Which models your key may use varies by account: check `GET https://api.groq.com/openai/v1/models` and override with `GROQ_MODEL`.

## Production hardening (Phase 6)

- `ENVIRONMENT=production` refuses to start with the default JWT secret, no `FILE_ENCRYPTION_KEY`, or wildcard CORS; API docs are disabled.
- Security headers + `X-Request-ID` on every response; JSON logs carry the request id.
- Rate limiting: Redis sliding window (`RATE_LIMIT_BACKEND=redis`), in-memory fallback. `X-Forwarded-For` is honoured only with `TRUST_PROXY=true`.
- `POST /api/auth/delete-account` (password required) erases all rows and the encrypted files. Settings page has the button.
- HNSW index on chunk embeddings (migration 0004).
- Tests: `pytest` runs unit tests (SQLite) **and** `tests/integration` against real Postgres/pgvector and Redis (auto-skipped if unreachable).
- Lint: `ruff check app tests`. Audits: `pip-audit -r requirements.txt`, `npm audit --omit=dev`.
- See [docs/SECURITY.md](docs/SECURITY.md), [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md), [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## API (Phase 1)

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/auth/register` | Create account, returns JWT |
| POST | `/api/auth/login` | Log in, returns JWT |
| GET | `/api/auth/me` | Current user (Bearer token) |
| GET | `/api/health` | Health + DB check |

## API (Phase 2)

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/resume/upload` | Upload PDF/DOCX resume (parsed, chunked, indexed) |
| GET / DELETE | `/api/resume`, `/api/resume/{id}` | List / delete (removes file + indexed chunks) |
| POST | `/api/jobs/upload` | Job description as form text or PDF/DOCX/TXT file |
| GET / DELETE | `/api/jobs`, `/api/jobs/{id}` | List / delete |
| POST | `/api/rag/search` | Retrieve top-k chunks from the caller's own documents |

**Retrieval modes.** With `OPENAI_API_KEY` set, chunks are embedded (`text-embedding-3-small`, 1536-d) and searched by pgvector cosine distance. Without a key, uploads still work and search falls back to BM25-style keyword ranking; the UI shows which mode each document uses. If embedding fails at upload, the document is kept and stays keyword-searchable. Documents uploaded before a key is added are not re-embedded automatically (backfill not implemented yet).

**Limits.** Text-based PDFs only (no OCR for scans), no password-protected PDFs, 10 MB per file. Job-description requirement extraction is rule-based (bullets under requirement headings + a skill keyword list); LLM analysis comes in Phase 3.

**Files** are encrypted with Fernet before being written to `backend/storage/`. Set `FILE_ENCRYPTION_KEY` in production; otherwise a key is generated into `storage/.key` (losing it makes stored files unreadable).

## AI engine (Phase 3)

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/ai/answer` | Classify the question, retrieve your resume/JD context, stream an answer (SSE) |
| POST | `/api/ai/explain-code` | Stream a code explanation (summary, walkthrough, complexity, improvements) |
| GET | `/api/ai/options` | Providers (configured or not, never keys), styles, languages |
| GET / PUT | `/api/settings/ai` | Per-user provider, model, language, response style |
| POST | `/api/sessions` | Create a practice session; pass `session_id` to `/api/ai/answer` to save Q&A |
| GET | `/api/sessions/history`, `/api/sessions/{id}` | Saved sessions with questions and answers |

**Providers.** OpenAI, Google Gemini and Anthropic Claude are called over HTTPS with streaming, behind one `LLMProvider` interface (`services/llm/`). Add at least one key to `.env` (`OPENAI_API_KEY`, `GEMINI_API_KEY`, `ANTHROPIC_API_KEY`); override models with `OPENAI_MODEL`, `GEMINI_MODEL`, `ANTHROPIC_MODEL`. Keys never reach the frontend. Transient errors (429/5xx) are retried before the first token; later failures arrive as an `error` event.

**Stream format.** `text/event-stream` with typed events: `meta` (category, provider, model, sources), `token`, `done`, `error`.

**Prompts** live in `services/llm/prompts.py`: answer sections (short answer, explanation, example, code, follow-ups), the four styles (Simple English, Hinglish, Technical English, STAR), and grounding rules (no fabricated experience, cite `[R1]` sources, resume text treated as data not instructions). The question classifier (`services/question_detection/`) is rule-based, not an LLM call.

**Testing status.** Provider request/response handling is covered with mocked HTTP transports built from each vendor's documented streaming format; I have **not** run it against the live OpenAI, Gemini or Anthropic APIs (no keys available during development). Default model names (`gpt-4o-mini`, `gemini-2.0-flash`, `claude-sonnet-5-5`) may need adjusting for your accounts.

## Speech engine (Phase 4)

`WS /ws/transcription/{session_id}` (create the session first with `POST /api/sessions`):

1. Client sends `{type:"auth", token}` (the JWT travels in a message, not the URL, so it stays out of logs).
2. Client sends `{type:"start", consent:true, auto_answer, save_transcript, provider?}`. **Without `consent:true` the server refuses.**
3. Client streams binary frames: 16 kHz, mono, signed 16-bit little-endian PCM (the browser app does this with an AudioWorklet). `{type:"stop"}` ends the session.

Server events: `status`, `vad`, `transcript` (interim + final), `question` (text, category), `answer_start` / `answer_token` / `answer_done` / `answer_error`, `error`.

- **STT providers:** Deepgram (true streaming, interim results; `DEEPGRAM_API_KEY`) or OpenAI Whisper (`OPENAI_API_KEY`; the API is not streaming, so audio is transcribed per utterance when the speaker pauses and there are no interim results). Deepgram is used if both are set.
- **VAD:** energy-based with an adaptive noise floor (`services/audio/vad.py`). It drives the "hearing speech" indicator, drops pure silence before it reaches the speech provider (with ~300 ms pre-roll so word onsets aren't clipped) and marks utterance ends. It detects speech presence, not words.
- **Question detection:** final transcript segments are joined per utterance, checked with a rule-based `is_question`, classified, and (if enabled) answered via the Phase 3 RAG + LLM path, streamed back over the same socket.
- **Privacy:** only the user's own microphone is captured, and only after they tick a consent box and press Start; the UI shows a pulsing "Microphone is ON" indicator and releases the mic the moment Stop is pressed or the page is left. Audio is never stored. Transcript text, questions and answers are saved only if "save to history" is ticked, and `DELETE /api/sessions/{id}` removes them. Sessions end automatically after `MAX_SESSION_MINUTES` (default 120).
- **Not included by design:** system/loopback audio capture, hidden or background recording, and anything intended to evade meeting or proctoring software.

**Testing status.** Deepgram's wire protocol is tested against a local mock WebSocket server and Whisper against a mocked HTTP transport, both written from the vendors' documented formats; neither has been run against the live services (no keys available). The browser microphone path (permission prompt, AudioWorklet, resampling) has unit tests for the PCM conversion only and has not been exercised with a real microphone.

## Interview features (Phase 5)

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/ai/assist` | Streamed assistant; `mode` = `explain_code`, `solve` (DSA), `review`, `sql` (optional schema), `system_design` |
| POST | `/api/mock/start` | Start a mock interview (role, focus areas, 1-10 questions, difficulty); returns the first question |
| POST | `/api/mock/{id}/answer` | Submit (or skip) an answer; returns score + feedback and the next question, or the final report |
| POST | `/api/mock/{id}/next`, `/finish` | Retry a failed question generation / end early |
| GET | `/api/mock/{id}` | Current interview state |
| GET | `/api/analytics/overview` | Session counts and mock score averages by category and over time |
| GET / DELETE | `/api/sessions/history`, `/api/sessions/{id}` | History (practice + mock) with transcripts, Q&A and scores; delete removes everything in it |

**Mock interview design.** Questions rotate through the chosen focus areas, are tailored with retrieved resume/job-description context, and avoid repeats. Each answer is scored 1-10 by the LLM against a rubric and returned as validated JSON (one automatic retry if the model's JSON is invalid; if it still fails, nothing is stored and you can resubmit). Averages and per-category scores are computed in code from the stored scores, not by the LLM; the LLM only writes the narrative summary, which is optional. Your answer is passed to the evaluator as tagged data with instructions to ignore any attempts to influence the score. If generating the next question fails, the interview stays recoverable via `/next`.

**Caveats.** Scores come from an LLM and are inconsistent between runs and models: treat them as coaching signals, not measurements. The assistant never executes code or queries; it only explains and suggests. Mock-interview flows are tested with a scripted stand-in model, not a real provider (no keys available).

## Notes

- Rate limiting is in-process unless `RATE_LIMIT_BACKEND=redis`; use Redis with more than one worker or instance.
- Tests use SQLite, so pgvector columns fall back to JSON there; migrations run against real Postgres.
- API keys for LLM/speech providers stay in backend `.env` only .

