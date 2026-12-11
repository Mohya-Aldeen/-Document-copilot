# Backend (FastAPI)

Document Copilot API service. Run everything from this `backend/` folder.

## Setup

```powershell
uv sync
# Only needed when running the SEC ingestion pipeline:
uv sync --group ingest
copy .env.example .env   # then fill in real values
```

Required environment variables are listed in `.env.example`. The app loads them from `backend/.env` locally. Never commit a real `.env` file.

## Run locally

```powershell
uv run python -m uvicorn app.main:app --reload --port 8001
```

- API: http://127.0.0.1:8001
- Health check: http://127.0.0.1:8001/health

Use `uv run` so commands use the project virtual environment.

## Deploy on Vercel (free Hobby plan)

Create a **separate Vercel project for the backend** using this same GitHub repository:

1. Import `Mohya-Aldeen/-Document-copilot` into Vercel.
2. Set **Root Directory** to `backend`.
3. Use the detected Python / FastAPI framework preset. The entrypoint is configured as `app.main:app` in `pyproject.toml`.
4. Add the three API runtime variables in Vercel Project Settings → Environment Variables: `SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `OPENAI_API_KEY`. `SUPABASE_SERVICE_ROLE_KEY` is only needed for one-off ingestion writes, and `DATABASE_URL` is only needed for Alembic migrations; keep those out of the hosted API unless you deliberately run those operations there. Use Production and Preview as needed.
5. Set `ALLOWED_ORIGINS` to the frontend origin only, for example `https://mohya-aldeen.github.io` (no repository path and no trailing slash).
6. Deploy, then open the deployed `/health` URL. It should return `{"status":"ok"}`.

Vercel runs this FastAPI application as a serverless function. It does not need a manually configured Uvicorn start command or a manually supplied `PORT`. The local `PORT` default remains 8000.

Keep these values backend-only: `SUPABASE_SERVICE_ROLE_KEY`, `DATABASE_URL`, and `OPENAI_API_KEY`. Never place them in frontend variables or GitHub source files. The browser uses only the Supabase publishable/anon key.

## Required backend environment variables

| Variable | Purpose |
|---|---|
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_ANON_KEY` | Supabase publishable/anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Optional; only for one-off ingestion writes |
| `DATABASE_URL` | Optional; only for Alembic migrations |
| `OPENAI_API_KEY` | Backend-only OpenAI API key |
| `OPENAI_CHAT_MODEL` | Chat model; default `gpt-4o-mini` |
| `OPENAI_EMBEDDING_MODEL` | Embedding model; default `text-embedding-3-small` |
| `OPENAI_EMBEDDING_DIMENSIONS` | Embedding dimensions; default `1536` |
| `ASSISTANT_MAX_TOOL_ROUNDS` | Maximum agent tool rounds; default `24` |
| `INGEST_CHUNK_MAX_TOKENS` | Ingestion chunk token budget; default `512` |
| `ALLOWED_ORIGINS` | Comma-separated frontend origins |
| `PORT` | Local server port; defaults to `8000` and is not needed on Vercel |

Use the Supabase direct database URI where possible. If the direct host is unreachable on a network without IPv6, use the Supabase **Session pooler** URI (port 5432), not the transaction pooler.

## Authentication and multiple users

The frontend uses Supabase email/password sign-up and sign-in. Supabase Auth must allow new user sign-ups. If email confirmation is enabled, users must confirm the message sent to their email before signing in. Add the deployed frontend URL (including its GitHub Pages repository path) to Supabase Auth → URL Configuration → Redirect URLs.

The API verifies the bearer token against Supabase Auth for each request. Chat tables use Row Level Security so each authenticated user can access only their own threads and messages. On the first chat thread, the API creates or updates that user's `profiles` row through the user's own authenticated Supabase client; the `profiles_insert_own` and `profiles_update_own` policies enforce `auth.uid() = id`. Normal sign-up and chat usage therefore do not require the backend service-role key.

## Database migrations

Review the migration history before applying changes:

```powershell
uv run python -m alembic history
uv run python -m alembic upgrade head
```

Only run migrations if the existing Supabase database has not already been migrated.

## Tests

```powershell
uv run pytest -m "not integration"
```
