# System Design Notes

Quick reference for full-stack & backend interviews and architecture decisions.

## Core Building Blocks
- **API & Validation:** RESTful boundaries with Zod validation, rate limiting (token bucket / sliding window), and idempotency keys for payment/mutation endpoints.
- **Database Scaling (PostgreSQL):**
  - Start with proper B-tree/composite indexes aligned to `WHERE` + `ORDER BY` clauses.
  - Use cursor-based pagination (`WHERE id < cursor LIMIT N`) instead of large `OFFSET`s.
  - Read replicas for read-heavy workloads; connection pooling (PgBouncer / Prisma Accelerate) for serverless/Vercel.
- **Caching:** Next.js `fetch` / `revalidateTag` for app-level caching; Redis for session state, rate limits, and hot read-through caches.
- **Async Work:** Offload emails, PDF/DOCX generation, and webhooks to background queues so request latency stays low.
- **Frontend Performance:** Push data fetching to Server Components, stream slow sections with `<Suspense>`, virtualize long lists (TanStack Virtual), and optimize `LCP`/`INP`/`CLS`.
