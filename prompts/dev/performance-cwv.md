# Core Web Vitals & React Performance Optimization

**Use case:** Audit and fix LCP, INP, CLS, bundle size, and React re-render bottlenecks in Next.js/React apps.

## Prompt

```text
Audit the following Next.js / React code for performance and Core Web Vitals (LCP, INP, CLS).

Check specifically for:
1. LCP: Missing `next/image` sizing/`priority`, render-blocking scripts/fonts, slow client-side waterfalls that should be Server Components.
2. INP: Heavy synchronous work in event handlers, unvirtualized large lists/tables (suggest TanStack Virtual where needed), unnecessary re-renders from broad Zustand selectors or unstable props.
3. CLS: Unsized images/iframes, layout-shifting skeletons or conditional mounts.
4. Bundle & Splitting: Heavy client libraries that should use `next/dynamic` or stay on the server.

Output:
- Prioritized list of bottlenecks (High / Medium / Low impact).
- Exact refactored code for the top fixes.
- How to verify each fix in Chrome DevTools (Performance / Lighthouse).
```
