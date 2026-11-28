# Database Schema Design (PostgreSQL / Prisma / MongoDB)

**Use case:** Design or review a clean, normalized, scalable database schema from product requirements.

## Prompt

```text
Design a production-ready database schema for the following requirements.

Target DB/ORM: [PostgreSQL + Prisma ORM / MongoDB]
Requirements:
[Describe entities, relationships, access patterns, and expected scale]

Instructions:
1. Provide the complete schema (Prisma `schema.prisma` models or MongoDB collection schemas).
2. Include proper primary/foreign keys, `onDelete` behaviors, enums, and `createdAt`/`updatedAt` fields.
3. Add composite/single indexes based on the stated query and filter patterns.
4. Note any trade-offs (normalization vs. denormalization, pagination strategy) in 3-5 bullet points.
```
