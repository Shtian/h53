# Høgfjellia 53

Høgfjellia 53 is a cabin companion site built with Next.js 15.5 App Router and TypeScript 5.5. It provides living documentation for cabin owners and guests, including local weather, how-to articles, a Convex-backed guestbook with media uploads, and a playful egg-ordering tool for planning breakfast runs.

## Features
- **Weather-forward header** – Server components cache hourly snapshots from the yr.no API and stream the result to the sticky header so visitors always see the latest on-site conditions.
- **Article knowledge base** – Markdown files in `content/articles` are parsed at build time and rendered with rich typography, making it easy to document house rules or maintenance procedures without touching Convex.
- **Authenticated guestbook** – Clerk protects every route except `/` and `/egg`, and Convex (`guestbookEntries`, `messages`) stores signed-in visitor memories plus associated photos in Convex storage.
- **Egg ordering sandbox** – `/egg` demonstrates a lightweight client-side workflow with optimistic UI for seasonal produce requests.
- **Production-ready tooling** – Biome for linting/formatting, Vitest for unit tests, Playwright for e2e flows, and Sentry instrumentation hooks for server/edge runtimes.

## Tech Stack
- Next.js 15.5 (App Router) + React 19
- TypeScript 5.5 in strict mode
- Tailwind CSS 4.1 + Radix UI primitives + shadcn-inspired components
- Clerk authentication (magic links)
- Convex 1.27 functions + file storage
- Local markdown content bundle checked into the repo

## Getting Started
1. **Install dependencies** (Node 20+ recommended):
   ```bash
   pnpm install
   ```
2. **Set up environment variables** – copy `.env.example` if present or create `.env.local`/`.env` with at least:
   ```bash
   NEXT_PUBLIC_CONVEX_URL="https://<your-convex-deployment>.convex.cloud"
   CONVEX_DEPLOYMENT=your-convex-deployment-id
   CLERK_PUBLISHABLE_KEY=pk_live_...
   CLERK_SECRET_KEY=sk_live_...
   CLERK_JWT_ISSUER_DOMAIN=https://<your-clerk-issuer>.clerk.accounts.dev
   YRNO_COORDINATES=61.17553,10.63208 # defaults to the cabin lat/long
   ```
   - `NEXT_PUBLIC_CONVEX_URL` is required by `ConvexClientProvider` at runtime.
   - `CLERK_JWT_ISSUER_DOMAIN` wires Convex auth to Clerk.
   - Override `YRNO_COORDINATES` if you want weather for another location.
3. **Run Convex locally** (required for the guestbook UI):
   ```bash
   pnpm convex:dev
   ```
4. **Start Next.js** in another terminal:
   ```bash
   pnpm dev
   ```
5. Visit http://localhost:3000 and sign in with a Clerk account to access the guestbook pages.

## Content Workflow
- Articles live in `content/articles/*.md`. Each file must include frontmatter that matches the schemas in `src/lib/articles`.
- Components in `src/components/articles` render teasers and full posts; the `ArticleList` handles ordering based on the metadata returned by `getOrderedArticleSummaries`.
- To add or edit documentation, commit the updated markdown files; no database migration is required.

## Quality Gates & Scripts
- `pnpm lint` – Biome check (required before merging).
- `pnpm test` – Vitest unit/integration tests.
- `pnpm test:e2e` – Playwright end-to-end suite (set `PLAYWRIGHT_BASE_URL` to test against a deployed preview).
- `pnpm build` – Production build (Next.js + Convex codegen) used by CI.
- `pnpm format` – Apply Biome formatting fixes.

## Deployment Notes
- Convex deployment/environment variables must be set in your hosting provider; see `convex/auth.config.ts` for the Clerk issuer handshake.
- Sentry config files (`sentry.edge.config.ts`, `sentry.server.config.ts`) are included; set the usual `SENTRY_*` keys if you want telemetry.
- Only `/` and `/egg` are public routes (`src/middleware.ts`); all other pages will redirect to Clerk sign-in when unauthenticated.

## Contributing
1. Fork/branch from `main` with the prefix `codex/`.
2. Make changes and keep commits focused.
3. Run `pnpm lint` (and other relevant scripts) locally.
4. Open a PR with a summary of the problem, the fix, and verification notes.

Questions or improvements? Open an issue or start a discussion in your GitHub project tracker.
