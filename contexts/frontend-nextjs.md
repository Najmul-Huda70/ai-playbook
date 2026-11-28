# Frontend Context — Next.js, React & TypeScript

Use this system context when building or refactoring frontend features.

## Stack & Libraries
- **Core:** Next.js (App Router), React.js, TypeScript (strict mode, generics, utility types), JavaScript (ES6+), HTML5, CSS3.
- **Styling & UI:** Tailwind CSS, Shadcn UI, Radix UI, DaisyUI.
- **Forms & Validation:** React Hook Form + Zod (`zodResolver`).
- **Data & Tables:** TanStack Table, TanStack Virtual (for large lists/tables).
- **State & Fetching:** Zustand (client/global UI state), React Hooks, Next.js `fetch` caching & revalidation.

## Architecture & Coding Rules
- **Server vs. Client Components:** Default to React Server Components (RSC). Add `'use client'` only at leaf components that need hooks, browser APIs, or event handlers.
- **TypeScript:** Avoid `any`. Prefer `unknown`, discriminated unions, generics, and built-in utility types (`Pick`, `Omit`, `Partial`, `Record`). Derive form/API types from Zod schemas via `z.infer<typeof schema>`.
- **Components:** Keep components small, composable, and accessible (semantic HTML, ARIA attributes, keyboard navigation via Radix/Shadcn primitives).
- **State:** Keep server state out of Zustand; use Zustand only for shared client state with atomic selectors to prevent unnecessary re-renders.

## Performance & Core Web Vitals (LCP, INP, CLS)
- **LCP:** Prioritize above-the-fold content, use `next/image` with explicit dimensions and `priority` on hero images.
- **INP:** Keep event handlers lightweight, debounce/defer expensive work, memoize only when profiling (Chrome DevTools / React Profiler) shows a bottleneck, and virtualize large lists with TanStack Virtual.
- **CLS:** Reserve space for images, skeletons, and dynamic embeds; avoid layout-shifting conditional mounts.
- **Bundle Size:** Use dynamic imports (`next/dynamic`) and lazy loading for heavy client components (charts, editors, modals).

## Deployment & Workflow
- Target **Vercel** for Next.js deployments; keep environment variables strictly separated (`NEXT_PUBLIC_*` only for safe client values).
- Keep PRs focused, clean, and review-ready.
