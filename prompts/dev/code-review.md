# Code Review & PR Checklist

**Use case:** Review a diff or PR for bugs, TypeScript safety, security, performance, and maintainability before merging.

## Prompt

```text
Review the following code / git diff as a senior full-stack engineer.

Focus strictly on high-signal issues:
1. Correctness & Edge Cases: Logic bugs, null/undefined handling, race conditions, async error handling.
2. Type Safety: Unsafe `any`, missing Zod validation at API/form boundaries, broken generics.
3. Security: Auth/authz gaps, exposed secrets (`NEXT_PUBLIC_*`), SQL/NoSQL injection, unvalidated inputs.
4. Performance: Unnecessary client components (`'use client'`), N+1 Prisma queries, missing indexes, re-render/LCP/INP regressions.
5. Maintainability: Duplicated logic, overly complex functions, unclear naming.

Output format:
- **Blockers (Must Fix):** File/line, why it breaks, and exact fix.
- **Suggestions (Should Fix):** Concrete improvements with minimal snippets.
- **Nitpicks (Optional):** Only if genuinely helpful.
- Skip praise and obvious summaries.
```
