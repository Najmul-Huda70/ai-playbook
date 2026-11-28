# Prompt Engineering Notes

Concise patterns that consistently improve output quality.

## High-Signal Patterns
- **Constraints Over Adjectives:** Replace vague words ("clean, great, best") with concrete rules ("no `any`, validate with Zod, max 3 bullet points").
- **Output Contract:** Always specify the exact output format (JSON, diff, table, or code block) and what to *omit* ("skip praise and summaries").
- **Few-Shot Examples:** 1–2 concrete input/output examples beat 10 lines of explanation for formatting-sensitive tasks.
- **Negative Constraints:** Explicitly forbid common failure modes ("Do not invent missing APIs", "Do not modify unrelated files").
- **Decompose Multi-Step Work:** Split `Extract -> Verify -> Format` or `Plan -> Implement -> Test` instead of cramming everything into one unstructured paragraph.
