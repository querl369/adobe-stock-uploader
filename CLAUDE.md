# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Adobe Stock Uploader — an AI-powered web app for photographers to upload images, generate Adobe Stock-compliant metadata (title, keywords, category) via OpenAI Vision API, and export CSV files for Adobe Stock submission.

## Commands

| Task                       | Command                                                                                                             |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Browser automation         | `playwright-cli` skill in `.claude/skills/playwright-cli/` — use for screenshots, form testing, visual verification |
| Dev (client + server)      | `npm run dev`                                                                                                       |
| Dev client only            | `npm run dev:client`                                                                                                |
| Dev server only            | `npm run dev:server`                                                                                                |
| Run all tests              | `npm test`                                                                                                          |
| Run tests in watch mode    | `npm run test:watch`                                                                                                |
| Run a single test file     | `npx vitest run tests/metadata.service.test.ts`                                                                     |
| Run tests matching pattern | `npx vitest run -t "pattern"`                                                                                       |
| Test coverage              | `npm run test:coverage`                                                                                             |
| Build (Vite client)        | `npm run build`                                                                                                     |
| Production start           | `npm start`                                                                                                         |

There is no separate lint command. Formatting is handled by Prettier via lint-staged on pre-commit.

## Architecture

**Two-part app:** React SPA (Vite, port 5173) + Express API (port 3000). Vite proxies `/api` to Express in dev.

### Figma Reference

`references/Elegant Minimalist Web App (1)/src/` contains exact UI specs from Figma. **Always compare implementation against these files for UI stories** — check layout, typography, class names, placeholders, and label text.

### Backend (`src/`)

- **`server.ts`** — Express entry point, mounts all routes and middleware
- **`src/api/routes/`** — Route modules (upload, batch, csv, health)
- **`src/api/middleware/`** — Error handler with `asyncHandler` wrapper, correlation IDs, rate limiting, session tracking
- **`src/services/`** — Business logic layer: `MetadataService` (OpenAI Vision; calls gpt-6-luna with `reasoning_effort: 'none'` (gpt-6 models reject `'minimal'`; the SDK 6.x types need a cast) — without it the model burns through `OPENAI_MAX_TOKENS` (4000) on internal reasoning and returns empty content), `TempUrlService` (Sharp compression + temp URL hosting), `ImageProcessingService` (orchestration with p-limit concurrency), `CsvExportService`, `CategoryService` (Adobe Stock taxonomy), `MetadataValidationService`, `BatchTrackingService`, `SessionService`
- **`src/config/container.ts`** — Singleton DI container. Services created in dependency order, exported as `services`. Call `container.reset()` in tests
- **`src/config/app.config.ts`** — Zod-validated env config, exits on validation failure
- **`src/models/errors.ts`** — Typed error hierarchy: `AppError` → `ValidationError`, `NotFoundError`, `RateLimitError`, `ProcessingError`, `ExternalServiceError`
- **`src/utils/retry.ts`** — Generic `withRetry<T>()` with exponential backoff, used by MetadataService and ImageProcessingService

### Frontend (`client/`)

- **`client/src/app.tsx`** — Thin orchestrator with DropZone, view state routing, and event handlers
- **`client/src/components/`** — AppHeader, AppFooter, UploadView, ProcessingView, ResultsView
- **`client/src/components/ui/`** — shadcn/ui component library (Radix-based, do NOT modify)
- **`Input` validation:** `aria-invalid={!!error}` auto-triggers red border via built-in `aria-invalid:border-destructive` — no custom CSS needed for field errors
- **`client/src/api/client.ts`** — Typed API client (uploadImages, startBatchProcessing, getBatchStatus, cleanup)
- **`client/src/types/index.ts`** — Shared TypeScript interfaces
- **`client/src/utils/csv.ts`** — CSV generation and download utilities
- Built with Vite + React SWC plugin, Tailwind CSS v4 (`@tailwindcss/vite` plugin)
- **Note:** The root `App.tsx` is a stale prototype — ignore it. The working app is `client/src/app.tsx`

### Input Constraints

`maxLength` does NOT prevent paste — enforce character constraints in `onChange`: `value.replace(/[^a-zA-Z]/g, '').slice(0, N).toUpperCase()`

### Tailwind CSS

Tailwind CSS v4 with `@tailwindcss/vite` plugin generates utility classes dynamically. Source CSS is `client/src/index.css` with `@import "tailwindcss"`, `@theme inline` for shadcn/ui variables, and custom effects (grain, lava-lamp). All Tailwind utility classes work — no pre-built limitations.

### Path Aliases

Configured in both `tsconfig.json` and `vitest.config.ts`:
`@/*` → `src/*`, `@api/*` → `src/api/*`, `@services/*` → `src/services/*`, `@models/*` → `src/models/*`, `@config/*` → `src/config/*`, `@utils/*` → `src/utils/*`

## Testing

- **playwright-cli** skill available at `.claude/skills/playwright-cli/` — use for visual verification, form testing, screenshots. For ngrok URLs, bypass interstitial with `playwright-cli run-code "async page => await page.setExtraHTTPHeaders({'ngrok-skip-browser-warning': 'true'})"`.
- **Framework:** Vitest with `globals: true` (no explicit imports for `describe`, `it`, `expect`)
- **All tests in** `tests/` directory. Backend tests: `*.test.ts`. Frontend component tests: `*.test.tsx` (use `// @vitest-environment jsdom` + `@testing-library/jest-dom/vitest` + `MemoryRouter` wrapper)
- **Patterns:** Heavy `vi.mock()` for external deps (OpenAI, config, logger, fs). Lightweight services (CategoryService) used as real instances. Factory helpers like `createValidTestMetadata()` for test data
- **Pre-commit hook** (Husky): runs full test suite, then lint-staged runs `vitest related` on changed files + Prettier

## Commit Message Format

```
ASU-{short 10-15 words description}
```

Examples: `ASU-Add unit tests for file manipulation and CSV writer`, `ASU-Fix image upload bug in batch processing endpoint`

## Versioning

`package.json` `version` is the source of truth. Bump with `npm version patch|minor|major` — project `.npmrc` auto-formats the commit as `ASU-Bump version to X.Y.Z` and creates a git tag `vX.Y.Z`. Version is surfaced in `/health` and `/health/ready` JSON (read at startup) and in the UI footer (baked at build time via Vite `define` as `__APP_VERSION__`, declared in `client/src/vite-env.d.ts`).

## Key Environment Variables

Copy `.env.example` to `.env`. Required: `OPENAI_API_KEY`. Model: `gpt-5-nano`. Server runs on port 3000 by default.

## Formatting

Prettier: single quotes, trailing commas (es5), 100 char width, 2-space indent, no parens on single arrow params.

## BMAD Method v6

Project uses BMAD Method v6 (`_bmad/` directory) with Claude Code slash commands in `.claude/commands/`. Key commands: `/bmad-help`, `/bmad-bmm-dev-story`, `/bmad-bmm-sprint-planning`, `/bmad-bmm-quick-spec`, `/bmad-bmm-create-story`. Planning artifacts output to `docs/`.
