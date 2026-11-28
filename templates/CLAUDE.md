# CLAUDE.md

Project instructions for Claude Code.

## Tech Stack
- `[e.g., Next.js App Router, TypeScript, Tailwind CSS, Shadcn UI, Prisma, PostgreSQL]`

## Key Commands
- Dev: `npm run dev`
- Typecheck: `npx tsc --noEmit`
- Lint: `npm run lint`
- Test: `npm test`

## Architecture & Conventions
- Prefer small, single-purpose functions and strict TypeScript types (no `any`).
- Validate all external inputs (API bodies, query params, forms, env vars) with Zod.
- Keep Server Components as the default; push `'use client'` to leaf components.
- Before finishing any task, run typecheck/lint/tests and report only observed results.
