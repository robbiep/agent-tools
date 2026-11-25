# <PROJECT NAME>

<1–2 sentence summary of what this sub-project does and who/what it is for.>

## Stack & Structure

- **Runtime & Language:** Strict TypeScript, Node.js LTS, `pnpm`
- **App Framework:** Next.js (App Router, `output: 'standalone'`)
- **UI:** Tailwind CSS + `shadcn/ui`
- **Database & Auth:** PostgreSQL (`pgvector`) + Drizzle ORM + Better Auth (portable Postgres—local Docker / Supabase / Neon in dev; Cloud SQL / RDS in prod)
- **AI & Agents:** Vercel AI SDK (`ai`) + Zod; fall back to direct official SDKs (`@google/genai`, `@anthropic-ai/sdk`, `openai`) when day-zero provider features are needed
- **Background Jobs:** `pg-boss` (Postgres-backed queue running via a dedicated worker entrypoint)
- **Storage:** S3-compatible SDK (`@aws-sdk/client-s3` for local MinIO/RustFS, R2, S3, or GCS)
- **Observability:** Postgres `agent_runs` / `tool_calls` tables + OpenTelemetry hooks via Vercel AI SDK (exportable to Langfuse / Phoenix / Cloud Trace)
- **Testing & Quality:** Biome (or ESLint) + Vitest + Playwright
- **Deployment:** Portable dual-entrypoint Docker container (`web` + `worker`) targeting GCP Cloud Run / AWS ECS / Fly.io / Railway
- **Key paths:**
  - `src/app/` — App Router pages, layouts (RSC reads), and Server Actions
  - `src/app/api/` — Route Handlers for AI streaming and webhooks only
  - `src/db/` — Drizzle schema, migrations, `queries/`, and `mutations/`
  - `src/auth/` — Better Auth configuration and session helpers
  - `src/ai/` — Agent loops, Zod tool definitions, prompts, and telemetry hooks
  - `src/worker.ts` — `pg-boss` background job runner entrypoint
  - `src/components/` — `shadcn/ui` primitives and leaf `'use client'` UI components
  - `tests/` — Vitest unit/integration tests and Playwright E2E tests
  - `Dockerfile` & `docker-compose.yml` — Container build and local Postgres/S3 stack

## Commands

Run from this sub-project directory (adjust script names if this project customizes them):

- **Install:** `pnpm install`
- **Local Services:** `docker compose up -d` (Postgres + `pgvector`, optional S3-compatible bucket)
- **DB Migrate:** `pnpm db:migrate`
- **Dev (Web):** `pnpm dev`
- **Dev (Worker):** `pnpm dev:worker`
- **Build:** `pnpm build`
- **Test:** `pnpm test` (and `pnpm test:e2e` for Playwright)
- **Lint / Typecheck:** `pnpm lint && pnpm typecheck`

## Conventions & Gotchas

- **Idiomatic Next.js data flow:**
  - **Reads:** Server Components call typed functions in `src/db/queries/*`.
  - **Mutations:** Server Actions call `src/db/mutations/*` + `revalidatePath`.
  - **Streaming & Webhooks:** Route Handlers under `src/app/api/*` only.
- **Hard server/client boundary:** Put `import 'server-only'` at the top of `src/db/*`, `src/auth/*`, and `src/ai/*`. Keep `'use client'` pushed down to leaf interactive components.
- **Validate every Server Action:** Always verify the Better Auth session and parse inputs with Zod inside every Server Action—never rely on middleware alone.
- **Cloud-native portability (no vendor lock-in):** Do not use Vercel-only primitives (Vercel KV, Blob, Cron) or Supabase-proprietary APIs (Supabase Auth, client-side RLS policies, Deno Edge Functions). Keep DB access pure Postgres + Drizzle and storage S3-compatible.
- **Dual-entrypoint container:** Ship one `output: 'standalone'` Docker image supporting two start commands—web (`node server.js`) and background worker (`node dist/worker.js`)—so `pg-boss` jobs never stall under Cloud Run CPU throttling.
- **AI observability:** Record multi-step agent executions and tool calls in Postgres (`agent_runs` / `tool_calls`) and enable Vercel AI SDK OpenTelemetry hooks so tracing can plug into Langfuse/Phoenix/Cloud Trace via env vars.
- **Required env var names (never commit values):** `DATABASE_URL`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, S3 storage vars (`S3_ENDPOINT`, `S3_BUCKET`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`), LLM provider keys (e.g., `GEMINI_API_KEY` / `ANTHROPIC_API_KEY` / `OPENAI_API_KEY`), and optional `OTEL_EXPORTER_OTLP_*`.
- <Add project-specific quirks, external API constraints, or non-obvious decisions here.>

## Overrides to Root `AGENTS.md` (Optional)

<!-- Remove this section if all root defaults apply. Example below: -->
- **Prototype / experiment mode:** Automated tests are optional for exploratory work; verify via manual smoke check and note what was checked.
