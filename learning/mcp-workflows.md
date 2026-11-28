# MCP Workflows Notes

Practical patterns for Model Context Protocol (MCP) integrations.

## Core Concepts
- **Tools:** Executable actions (query DB, search issues, inspect Figma, run browser actions).
- **Resources:** Read-only structured context exposed by an MCP server (schemas, docs, configs).
- **Security Hygiene:**
  - Keep tokens/credentials in environment variables (`${VAR}`), never hardcoded in `mcp-config.json`.
  - Use read-only DB credentials for exploratory/analytics MCP servers when write access isn't needed.
  - Limit filesystem MCP roots to the project directory.

## High-Value Dev Workflows
1. **Schema-Aware Coding:** Connect PostgreSQL/Prisma MCP -> inspect live tables -> generate accurate Zod + TypeScript types.
2. **Design-to-Code:** Connect Figma MCP -> pull design tokens & component structure -> map to Tailwind + Shadcn UI.
3. **PR & Issue Triage:** Connect GitHub MCP -> fetch PR diff + linked issue -> run `prompts/dev/code-review.md`.
