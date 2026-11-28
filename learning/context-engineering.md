# Context Engineering Notes

How to structure what the model sees so it stays accurate without context rot.

## Core Principles
- **Signal-to-Noise Ratio:** Only load files, schemas, and rules relevant to the active task. Bloated context degrades recall.
- **Separation of Concerns:**
  - *Permanent Rules (`contexts/`):* Tech stack, naming conventions, architecture boundaries.
  - *Task Instructions (`prompts/`):* Specific goal, input data, and output format.
- **Ground Truth First:** Point the agent to exact files (`schema.prisma`, `package.json`, `tsconfig.json`) rather than summarizing them from memory.
- **Progressive Disclosure:** Index files (`README.md`, directory trees) let the agent locate and read only the needed slice.
- **Fresh Context Per Task:** Start a new session or compact when switching from one unrelated feature/bug to another.
