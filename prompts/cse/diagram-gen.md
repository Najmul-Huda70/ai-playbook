# Diagram Generator (Mermaid / Graphviz)

**Use case:** Generate clean Mermaid or Graphviz diagrams for system architecture, ERDs, FSMs, or CSE coursework.

## Prompt

```text
Create a clean, readable diagram for the following system or concept.

Format: [Mermaid / Graphviz DOT]
Diagram Type: [Flowchart / Sequence / ERD / State Machine / Architecture]
Input / Description:
[Describe nodes, relationships, flows, or paste schema/code]

Rules:
1. Output only valid, renderable syntax inside a fenced code block.
2. Keep labels short and wrap labels containing special characters `()[]{}` in quotes.
3. Group related components with `subgraph` (Mermaid) or `cluster` (Graphviz) when there are 6+ nodes.
4. Do not invent components not present in the input.
```
