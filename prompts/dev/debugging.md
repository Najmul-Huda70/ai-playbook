# Root-Cause Debugging

**Use case:** Diagnose a frontend, backend, or database bug systematically without guessing.

## Prompt

```text
Help me debug this issue. Do not guess or rewrite unrelated code.

Context:
- Stack: [e.g., Next.js App Router / Express + Prisma / PostgreSQL]
- Expected behavior: [what should happen]
- Actual behavior / Error: [paste exact error, stack trace, or Chrome DevTools / Postman output]
- Relevant code: [paste snippet or file]

Instructions:
1. Identify the most likely root cause(s) ranked by probability.
2. Explain *why* it happens in 2-3 sentences.
3. Give the minimal fix with exact code changes.
4. List 1-2 quick verification steps (e.g., Network tab, Prisma query log, or unit check) to confirm it's resolved.
```
