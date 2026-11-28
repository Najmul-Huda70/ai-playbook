# GEMINI.md

Project instructions for Gemini / Antigravity.

## Stack & Environment
- **Frontend:** Next.js (App Router), React, TypeScript, Tailwind CSS, Shadcn UI / Radix UI, React Hook Form + Zod, Zustand.
- **Backend / DB:** Node.js, Express, PostgreSQL, Prisma ORM (or MongoDB).

## Commands
- Dev: `npm run dev`
- Build: `npm run build`
- Typecheck: `npx tsc --noEmit`
- Test: `npm test`

## Rules
- Read relevant files before editing; make minimal, focused diffs.
- Never use `any` or silence TypeScript/ESLint errors.
- Validate API and form boundaries with Zod.
- Keep Core Web Vitals (`LCP`, `INP`, `CLS`) and accessibility in mind for UI changes.
- Verify changes with `tsc --noEmit` and tests before concluding.
