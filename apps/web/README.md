# @praman/web

Next.js 16 (App Router) + React 19 + TypeScript frontend for **Praman**.

## Features & Routes (`src/app/`)

- **Marketing (`(marketing)/`)**: `/` (`LandingHero`, `FeatureHighlights`, `PipelineArchitecture`).
- **Auth (`(auth)/`)**: `/login`, `/register`.
- **Workspace (`(main)/`)**:
  - `/dashboard`: Overview dashboard.
  - `/profile`: Tabbed candidate profile editor and `ResumeImportModal`.
  - `/jobs`: Job list and `JobsKanbanBoard`.
  - `/jobs/new`: Create/analyze a new job description.
  - `/jobs/[id]`: Job detail view and `JobTrackerHub` (milestones, notes, dossier).
  - `/jobs/[id]/resume`: Tailored resume viewer, diff/export, and PDF/LaTeX download.

## Architecture

- **API Client (`src/lib/api-client.ts`)**: Handles `praman_auth_token` / `praman_refresh_token` and automatic `/auth/refresh` retries.
- **Data & Streaming**: TanStack React Query hooks (`src/hooks/api/*`) and SSE pipeline hook (`usePipelineStream.ts`).

## Environment Variables

| Variable | Description |
| --- | --- |
| `NEXT_PUBLIC_API_URL` | Base URL of `@praman/api` |

## Scripts

```bash
pnpm --filter @praman/web dev
pnpm --filter @praman/web build
pnpm --filter @praman/web start
pnpm --filter @praman/web lint
pnpm --filter @praman/web test:e2e
```
