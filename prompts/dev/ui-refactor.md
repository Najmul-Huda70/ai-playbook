# UI & Accessibility Refactor

**Use case:** Clean up messy JSX/Tailwind components into accessible, modular Shadcn UI / Radix UI / DaisyUI components.

## Prompt

```text
Refactor this React / Next.js UI component for cleanliness, accessibility, and maintainability.

Target UI stack: [Tailwind CSS + Shadcn UI / Radix UI / DaisyUI]
Component code:
[Paste component]

Requirements:
1. Keep visual behavior identical unless fixing an accessibility or layout bug.
2. Replace raw clickable `<div>`s with semantic HTML (`<button>`, `<a>`) and proper ARIA/keyboard support.
3. Extract repeated UI patterns into small, well-typed subcomponents (no `any`).
4. Clean up redundant Tailwind classes and ensure responsive + dark-mode compatibility.
5. Return the complete refactored component ready to paste.
```
