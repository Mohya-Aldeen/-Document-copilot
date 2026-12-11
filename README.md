# Document Copilot

An AI research assistant that lets analysts query a defined corpus of SEC filings in plain English and receive sourced, citable answers.

## Live application

- **Frontend:** https://mohya-aldeen.github.io/-Document-copilot/
- **Backend health:** https://document-copilot-api-mohya-aldeen.vercel.app/health

## Architecture

```text
React + Vite (GitHub Pages)
        |
        | HTTPS + Supabase Auth JWT
        v
FastAPI (Vercel Hobby)
   |           |
   v           v
Supabase     OpenAI
Postgres     Chat + embeddings
(pgvector)   (LLM + vectorization)
```

## Stack

| Layer | Technology |
|---|---|
| Frontend | React + TypeScript + Vite |
| Backend | Python 3.12 + FastAPI |
| Database | Supabase PostgreSQL + pgvector |
| Authentication | Supabase Auth (email/password) |
| Retrieval | Hybrid vector + full-text search |
| LLM | OpenAI |
| Embeddings | OpenAI `text-embedding-3-small` |
| Frontend hosting | GitHub Pages |
| Backend hosting | Vercel Hobby |

## Environment variables

### Frontend — GitHub Actions repository secrets

The Pages workflow reads these secrets when it builds the frontend:

| Secret | Value |
|---|---|
| `VITE_API_BASE_URL` | Set by the Pages workflow to the Vercel API URL |
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase publishable/anon key |

### Backend — Vercel project environment variables

Set `SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `OPENAI_API_KEY` in the backend Vercel project's settings. The service-role key and direct database URL are only needed for one-off ingestion and migrations, respectively.

Never expose `SUPABASE_SERVICE_ROLE_KEY`, `DATABASE_URL`, or `OPENAI_API_KEY` to the browser. Only the Supabase publishable/anon key belongs in frontend configuration.

## Deployment

### Frontend

The existing GitHub Actions workflow builds `frontend/` and publishes `frontend/dist` to GitHub Pages whenever `main` is updated. It sets the Vercel API URL directly; configure only `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` as GitHub Actions secrets.

### Backend

Import the same repository as a **separate Vercel project** and set its Root Directory to `backend`. The FastAPI entrypoint is configured in `backend/pyproject.toml`. Add the backend environment variables, deploy, and verify `/health` returns `{"status":"ok"}`.

### Supabase

Use the existing Supabase project. Ensure email/password sign-ups are enabled and add the frontend URL to Auth redirect URLs. Existing database migrations define per-user Row Level Security policies; do not re-run migrations against an already migrated database.

## Free-tier notes

Vercel Hobby is free for personal, non-commercial projects and has execution, memory, and usage limits. Supabase and GitHub Pages also have free-tier quotas and inactivity policies. The project does not run scheduled keep-alive jobs; a paused free Supabase project may need to be resumed from its dashboard.

## Project background

Document Copilot is a demonstration of an internal research assistant for a fictional investment research firm. It answers using a fixed corpus of SEC filings, cites supporting passages, and refuses unsupported claims rather than inventing evidence.
