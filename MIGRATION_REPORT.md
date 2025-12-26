# Migration Report – Python Backend ➜ Next.js Agent

## Overview
- Replaced the FastAPI + RAG backend with Node/Next.js App Router route handlers. All `/api/v1/*` endpoints now run inside the Next.js project (auth, chat, history, billing, audio).
- Removed Qdrant/embeddings usage. The chat agent is purely system-prompt driven (`prompts/system.md` + `lib/agent/runner.ts`).
- Added Prisma ORM models that mirror the previous SQLAlchemy schema, plus Redis-backed OTP/rate limiting utilities.
- `/uploads/*` is now served directly by Next.js. File ingestion stores metadata plus lightweight text summaries (PDF/DOCX via `pdf-parse`/`mammoth`) that are injected straight into the prompt—still no retrieval/vector DB.
- Legacy `/api/v1/rag/*` routes respond with `410 Gone` to signal RAG deprecation.

## Key Replacements

| Feature | Old Implementation | New Implementation |
| --- | --- | --- |
| Auth + OTP | FastAPI routers + Redis | `app/api/v1/auth/**` handlers using Prisma + Redis + JWT |
| Chat agent | FastAPI + Redis summaries + Qdrant retrieval | `app/api/v1/chat` + `lib/agent/runner.ts` (system prompt only) |
| History API | SQLAlchemy models | Next route handlers backed by Prisma |
| Billing endpoints | FastAPI billing router | `/app/api/billing/**` route handlers |
| Audio STT/TTS | OpenAI client via Python | `lib/audio/client.ts` with OpenAI-compatible REST + `/api/v1/audio/*` routes |
| Upload serving | Starlette static mount | `/uploads/[...path]/route.ts` streaming files from `UPLOADS_DIR` |
| Attachment context | RAG documents + Qdrant | Direct summaries via `lib/attachments/extract.ts` fed into the system prompt (bounded context) |
| Verification | Manual testing | `npm run verify` now drives OTP ➜ auth ➜ billing ➜ chat ➜ history ➜ audio |

## Files Added (Highlights)
- `prisma/schema.prisma`, `prisma/migrations/0001_init/migration.sql`
- `lib/env.ts`, `lib/db/prisma.ts`, `lib/redis/client.ts`, `lib/rate-limit.ts`
- `lib/agent/**`, `lib/llm/client.ts`, `prompts/system.md`
- `lib/chat/messages.ts`, `lib/files/storage.ts`, `lib/audio/client.ts`
- Route handlers under `app/api/**` covering auth, chat, history, billing, audio, uploads, rag-deprecation
- `scripts/verify.ts`, `MIGRATION_REPORT.md`, updated `README.md`

## Verification Steps
1. Configure `.env` (DB, Redis, JWT, LLM API key) and apply Prisma migrations.
2. Set dev-friendly flags (`OTP_DEV_MODE=true`, `AUDIO_STUB_MODE=true`) then run the app: `npm run dev` (port 3052).
3. Execute `npm run verify` – the script exercises OTP, `/api/v1/auth/me`, billing subscribe, chat, history CRUD, and audio STT/TTS. The script prints the failing endpoint if anything goes wrong.
4. Check the UI: history/sidebar/chat flows talk to the same `/api/v1/*` endpoints, and uploads now surface summaries directly inside the system prompt.

## Removed / Deprecated
- Python FastAPI server is no longer required at runtime (legacy folder retained for reference but unused).
- Qdrant embeddings, ingestion routines, and RAG endpoints are disabled (respond 410).
