# AuraHealth

An AI wellbeing-education companion: a FastAPI backend that streams live
responses from the Anthropic API, and a single-page frontend (landing page +
chat interface + guided breathing tool) served from the same container.

```
aurahealth/
├── backend/
│   ├── main.py              # FastAPI app: CORS, static hosting, routes
│   ├── app/api/chat.py      # POST /api/chat/stream — SSE streaming endpoint
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .env.example         # copy to .env and add your API key
├── frontend/
│   └── index.html           # landing page + chat UI + breathing widget (no build step)
├── docker-compose.yml
└── README.md
```

## How the streaming works

1. The browser POSTs the full chat history to `/api/chat/stream`.
2. The FastAPI backend (server-side only) calls `anthropic.Anthropic().messages.stream(...)`
   using an API key read from the environment — **the key never reaches the browser**.
3. Each token from the model is forwarded to the browser immediately as a
   Server-Sent Event (`event: token`), so the reply renders word-by-word
   instead of appearing all at once.
4. A `MEDICAL_KILLSWITCH` env var can instantly replace all AI replies with a
   fixed safety notice — useful for incidents, without a redeploy.

## Run locally (no Docker)

```bash
cd backend
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env      # then edit .env and paste your real ANTHROPIC_API_KEY
uvicorn main:app --reload --port 8000
```

Open **http://localhost:8000** — the same server hosts both the API and the frontend.

## Run with Docker

```bash
cd aurahealth
cp backend/.env.example backend/.env    # edit backend/.env and add your real API key
docker compose up --build
```

Open **http://localhost:8000**.

Or without Compose:

```bash
docker build -f backend/Dockerfile -t aurahealth .
docker run -p 8000:8000 --env-file backend/.env aurahealth
```

## Configuration (`backend/.env`)

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `ANTHROPIC_API_KEY` | Yes | — | Server-side key used to call the Anthropic API |
| `ANTHROPIC_MODEL` | No | `claude-sonnet-5` | Model ID used for chat completions |
| `ANTHROPIC_MAX_TOKENS` | No | `1024` | Max tokens per reply |
| `ALLOWED_ORIGINS` | No | `*` | Comma-separated CORS allow-list (lock this down in production) |
| `MEDICAL_KILLSWITCH` | No | `false` | Set `true` to override all replies with a safety notice |

## Notes on scope

This build focuses on making the **full requested pipeline actually work
end-to-end**: browser → FastAPI → Anthropic API → streamed tokens → browser,
packaged in one Docker image. The chat companion, hero landing page, and box
breathing widget are fully functional. Things like the 3D body-map triage
tool, a Postgres-backed journal with field-level encryption, and a separate
admin portal are real, multi-day features in their own right — happy to build
any of those next as a follow-up if you want to go further.

## Safety note

Aura is instructed (via the backend system prompt) to stay educational, avoid
diagnosing, and direct anything urgent to emergency services or a licensed
clinician. This is a demo, not a certified medical device.
