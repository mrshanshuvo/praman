# Praman — Deterministic AI Resume Tailoring & Application Platform

Praman (`v0.2.1`) is a `pnpm` + Turborepo monorepo for deterministic AI-assisted resume tailoring, job-description matching, outreach generation, PDF/LaTeX export, and application tracking.

- **Live Demo:** https://pramanito.vercel.app
- **Ownership:** Independent full-stack project by [Shahid Hasan Shovu](https://github.com/mrshanshuvo).

## Table of Contents

- [Key Features](#key-features)
- [Workspace Packages](#workspace-packages)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [Testing & CI](#testing--ci)
- [Deployment](#deployment)

## Key Features

- **Structured Candidate Profile & Resume Import** (`apps/api/src/modules/candidate/`): CRUD for personal info, experiences, projects, skills, education, and certifications, plus AI-assisted resume parsing/import (`POST /candidate-profile/parse-resume`, `POST /candidate-profile/import`).
- **Deterministic AI Pipeline with SSE Streaming** (`apps/api/src/modules/pipeline/`, `apps/api/src/modules/ai/`): Versioned LLM prompts (`jd-analyzer`, `candidate-matcher`, `resume-strategy`, `resume-generator`, `cover-letter`, `recruiter-email`) with Zod schema validation (`@praman/schemas`), token/cost telemetry (`AiGenerationLog`), and real-time Server-Sent Events (`@Sse(':jobDescriptionId/stream')`).
- **Resume Versioning, LaTeX & PDF Export** (`apps/api/src/modules/resume/`): Versioned tailored resumes, LaTeX generation (`latex.service.ts`), HTML-to-PDF rendering via `puppeteer-core` (`html-pdf.service.ts`), and Cloudflare R2 storage (`StorageService` with mock fallback when credentials are omitted).
- **Outreach & Job Tracker Hub** (`apps/api/src/modules/outreach/`, `apps/web/src/app/(main)/jobs/`): Cover letter and recruiter email generation, Kanban job board (`JobsKanbanBoard`), milestones, notes, and dossier tracking.

## Workspace Packages

| Package | Path | Description |
| --- | --- | --- |
| `@praman/api` | [`apps/api`](apps/api/README.md) | NestJS 12 REST + SSE API, Prisma 8 RC, AI orchestration, PDF/LaTeX, R2 storage |
| `@praman/web` | [`apps/web`](apps/web/README.md) | Next.js 16 (App Router) + React 19 + TanStack Query frontend |
| `@praman/schemas` | `packages/schemas` | Shared Zod schemas (`candidate`, `job-description`, `match`, `outreach`, `pagination`, `resume`, `strategy`) |

## Technology Stack

| Layer | Technology |
| --- | --- |
| **Monorepo** | `pnpm@12.4.2`, Turborepo 2, Biome 2 |
| **Backend (`apps/api`)** | NestJS 12 (ESM), TypeScript 6, Prisma 8 RC (`@prisma/orm-postgres`), PostgreSQL, `puppeteer-core`, AWS S3 SDK (Cloudflare R2), Helmet, Throttler, Terminus, Swagger |
| **Frontend (`apps/web`)** | Next.js 16 (App Router), React 19, Tailwind CSS 4, `shadcn`, TanStack React Query 5 |
| **Shared (`packages/schemas`)** | Zod 3, TypeScript 5 |
| **Testing** | Vitest + Supertest (`api`, `schemas`), Playwright (`web`) |

## Architecture

```mermaid
flowchart LR
    Web["@praman/web (Next.js 16)"] -- "REST + SSE" --> API["@praman/api (NestJS 12)"]
    Schemas["@praman/schemas (Zod)"] --> Web
    Schemas --> API
    API --> PG[("PostgreSQL (Prisma 8 RC)")]
    API --> LLM["OpenAI-Compatible LLM API"]
    API --> R2["Cloudflare R2 (S3 SDK)"]
    API --> PDF["puppeteer-core / LaTeX"]
```

## Prerequisites

- **Node.js** `22+`
- **pnpm** `12.4.2`
- **PostgreSQL** (or **Docker & Docker Compose** via `docker-compose.yml`)

## Installation & Setup

```bash
git clone <repository-url>
cd praman
cp .env.example .env
pnpm install
pnpm contract:emit
pnpm db:update
pnpm seed
```

## Environment Variables

Defined in `.env.example`, `apps/api/.env.example`, and `apps/api/src/core/config/env.config.ts`:

| Group | Variables |
| --- | --- |
| **Server & Web** | `NODE_ENV`, `PORT`, `FRONTEND_URL`, `NEXT_PUBLIC_API_URL` |
| **Database & Seed** | `DATABASE_URL`, `SEED_DEFAULT_PASSWORD` (and `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` in Docker) |
| **JWT Auth** | `JWT_SECRET`, `JWT_EXPIRES_IN`, `JWT_REFRESH_SECRET`, `JWT_REFRESH_EXPIRES_IN` |
| **AI / LLM** | `OPENAI_BASE_URL`, `OPENAI_API_KEY`, `AI_MODELS` (also accepts `AI_API_KEY`, `AI_MODEL`) |
| **Cloudflare R2** | `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME` |

## Available Scripts

Run from the repository root:

| Script | Description |
| --- | --- |
| `pnpm dev` | Start development servers via Turborepo |
| `pnpm build` | Build all packages and apps |
| `pnpm lint` / `pnpm lint:fix` | Run Biome / `oxlint` checks |
| `pnpm format` / `pnpm format:check` | Format or check formatting with Biome |
| `pnpm check` | Run lint, format, and type checks |
| `pnpm test` | Run Vitest unit/golden suites |
| `pnpm test:e2e` | Run E2E test suites |
| `pnpm contract:emit` | Emit Prisma 8 contract (`apps/api/src/core/database/contract.prisma`) |
| `pnpm db:update` | Push/update database schema from Prisma contract |
| `pnpm seed` | Seed initial database records |

## Testing & CI

- API unit & golden prompt tests: `pnpm --filter @praman/api test`
- API E2E tests: `pnpm --filter @praman/api test:e2e`
- Web Playwright E2E tests: `pnpm --filter @praman/web test:e2e`
- **31 test files** across API, shared schemas, and web E2E suites.
- GitHub Actions (`.github/workflows/ci.yml`) runs checks, builds, and tests on pushes and pull requests.

## Deployment

- `render.yaml`: Render deployment specification for the API.
- `docker-compose.yml`: Local containerized Postgres + API stack.
