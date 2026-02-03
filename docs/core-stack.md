# Core Stack & Integrations

## Default stack
- TypeScript 5.5 in strict mode with Next.js 15.5 App Router and React 19 for every surface.
- Tailwind CSS 4.1 provides the styling layer; stay CSS-first when possible.
- Clerk (email magic link) via `@clerk/nextjs` handles authentication across the app.
- Convex 1.27 powers backend logic using the existing collections; do not introduce new databases or tables. Convex file storage is only permitted where explicitly called out (see Feature Guidelines).
- Zod 4.1 is the schema/validation layer.
- The yr.no HTTP API helper supplies weather data when a feature calls for it.

## Supporting libraries
- Local markdown parsing is available for content workflows and should be reused rather than reimplementing.
- Keep all integrations aligned with the versions listed above unless a feature plan or maintainer explicitly approves an upgrade.

See [docs/feature-guidelines.md](./feature-guidelines.md) for feature-specific technology mixes and exceptions.
