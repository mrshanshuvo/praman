# @praman/api

NestJS 12 (ESM) + Prisma 8 RC + PostgreSQL backend powering **Praman**, providing candidate profile parsing, AI-assisted JD matching, resume strategy & generation, LaTeX/PDF export, outreach drafting, SSE pipeline streaming, and Cloudflare R2 storage.

## Modules (`src/modules/`)

- `auth` (`/auth`): JWT + refresh token authentication (`register`, `login`, `refresh`, `me`, `logout`).
- `candidate` (`/candidate-profile`): Profile CRUD and AI resume import/parsing.
- `job-description` (`/job-descriptions`): Job CRUD, application status, tracker dossiers, milestones, notes, telemetry, and pipeline triggers.
- `match`, `strategy`, `resume`, `outreach`: Dedicated endpoints for matching, strategy, versioned resumes, LaTeX/PDF export (`puppeteer-core`), cover letters, and recruiter emails.
- `pipeline` (`/pipelines/:jobDescriptionId` + `@Sse(':jobDescriptionId/stream')`): Orchestrated pipeline execution with live SSE progress events.
- `ai` (`AiService`): Versioned prompts (`src/modules/ai/prompts/*.v1.ts`) and token/cost logging (`AiGenerationLog`).
- `health` (`/health`, `/healthz`): Terminus health checks.

## Database & Storage

- **Prisma 8 Contract**: `src/core/database/contract.prisma`
- **Object Storage**: `src/core/storage/storage.service.ts` (Cloudflare R2 via `@aws-sdk/client-s3`, with local mock fallback when R2 credentials are omitted).
- **Swagger**: Served at `/api/docs` in non-production environments.

## Scripts

```bash
pnpm --filter @praman/api contract:emit
pnpm --filter @praman/api db:update
pnpm --filter @praman/api seed
pnpm --filter @praman/api dev
pnpm --filter @praman/api build
pnpm --filter @praman/api test
pnpm --filter @praman/api test:e2e
```
