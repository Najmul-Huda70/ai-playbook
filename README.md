# ai-playbook

Personal knowledge base for reusable AI system contexts, daily copy-paste prompts, project templates, and distilled engineering notes.

## Structure

- **[contexts/](contexts/)** — Permanent, stack-specific system instructions (`frontend-nextjs.md`, `backend-node-prisma.md`, `cp-cpp.md`, `iot-embedded.md`).
- **[prompts/](prompts/)** — Actionable, one-off task prompts split by domain:
  - `dev/` — Code review, debugging, Core Web Vitals, DB schema design, UI refactoring.
  - `cse/` — Exam prep, `.docx` question-paper Q&A generation, Mermaid/Graphviz diagrams.
  - `career/` — Resume tailoring and technical interview prep.
- **[templates/](templates/)** — Drop-in AI config files for new projects (`GEMINI.md`, `CLAUDE.md`, `.cursorrules`, `agent-rules.md`, `mcp-config.json`).
- **[learning/](learning/)** — Concise reference notes on prompt engineering, context engineering, MCP workflows, and system design.

## How to Use

1. **Pair Context + Prompt:** Load a file from `contexts/` as your system/project context, then paste a task from `prompts/`.
2. **Bootstrap a Repo:** Copy the relevant file from `templates/` into a new project root and customize the stack/commands.
3. **Keep Separation of Concerns:** Put permanent stack rules in `contexts/`, and one-off task instructions in `prompts/`.
