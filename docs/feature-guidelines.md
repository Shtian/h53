# Feature Guidelines

## 001-header
- Use TypeScript 5.5 (strict) with Next.js 15.5 App Router, React 19, Tailwind CSS 4.1, `@clerk/nextjs`, Convex 1.27, Zod 4.1, and the yr.no HTTP API helper.
- Reuse existing Convex collections; do not add new persistence layers for this feature.

## 001-a-website-for
- Maintain the TypeScript (strict) + Next.js 15.5 App Router stack with Tailwind CSS 4.1 (CSS-first), Zod v4, Convex backend, Clerk (email magic link), and yr.no weather integration.

## 002-complete-the-articles
- Ship with the same TypeScript 5.5 (strict), Next.js 15.5 App Router, React 19, Tailwind CSS 4.1, and Clerk auth baseline.
- Use the local filesystem markdown bundle that is checked into the repo plus the local markdown parsing helper.
- **No Convex usage for this feature**; rely solely on the filesystem content bundle.

## 003-guestbook-my-family
- Stack: TypeScript 5.5 (strict), Next.js 15.5 App Router, React 19, Tailwind 4.1, Clerk, Convex 1.27, and the shadcn UI dialog.
- You may use Convex storage plus Convex file storage for images, limited to the `familyMembers` and `guestbookEntries` tables.
