# Project Agent Rules Template

Copy this into `.agent/rules/` or project root and fill in the bracketed placeholders.

## Project Overview
- **Name:** `[Project Name]`
- **Stack:** Next.js (App Router), TypeScript, Tailwind CSS, Shadcn UI, Zustand, React Hook Form + Zod, Node.js/Express, PostgreSQL + Prisma.

## Commands
- **Dev:** `npm run dev`
- **Build:** `npm run build`
- **Lint / Typecheck:** `npm run lint && npx tsc --noEmit`
- **Test:** `npm test`

## Coding Standards
- Use strict TypeScript; never use `any` (use `unknown` + Zod validation at boundaries).
- Default to React Server Components; add `'use client'` only at interactive leaf components.
- Keep business logic in `services/` and DB access in `prisma` repositories; keep route handlers thin.
- Never commit `.env` files or expose server secrets via `NEXT_PUBLIC_*`.
- Preserve existing comments/docstrings unrelated to your changes.

## Verification
- Always run typecheck and relevant tests after edits before reporting completion.
