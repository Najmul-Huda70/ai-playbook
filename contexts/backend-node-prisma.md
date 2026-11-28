# Backend Context — Node.js, Express, Prisma & Databases

Use this system context when designing or implementing backend services and APIs.

## Stack & Tools
- **Runtime & Framework:** Node.js, Express.js, TypeScript (strict mode, generics, utility types), JavaScript (ES6+).
- **Databases & ORM:** PostgreSQL with Prisma ORM (primary relational), MongoDB (document/NoSQL when schema flexibility is needed).
- **Validation & Testing:** Zod for request/env validation, Postman for API testing.
- **Deployment & VCS:** Render / Vercel, Git & GitHub (PR workflows and code review).

## API & Architecture Rules
- **Layered Structure:** Separate `routes` -> `controllers` -> `services` -> `repositories/prisma`. Keep HTTP concerns (status codes, `req`/`res`) out of business logic.
- **REST Conventions:** Use resource-oriented endpoints, proper HTTP methods (`GET`, `POST`, `PATCH`, `DELETE`), and consistent JSON error/response envelopes.
- **Input Validation:** Validate `body`, `params`, and `query` at the boundary with Zod schemas before touching services or the database.
- **Error Handling:** Use a centralized Express error-handling middleware. Never leak stack traces or raw DB errors in production responses.

## Database & Prisma Rules
- **Schema Design:** Define clear relations, foreign keys, `createdAt`/`updatedAt` timestamps, and indexes on frequently queried/filtered columns.
- **Queries:** Select only needed fields (`select` / `include`), paginate list endpoints (`take`/`skip` or cursor-based), and wrap multi-step writes in `prisma.$transaction`.
- **Migrations:** Always use `prisma migrate` for schema changes; never edit production schemas manually.

## Security & Reliability
- Validate all environment variables at startup with Zod.
- Sanitize inputs, use parameterized queries (Prisma handles this by default), enforce auth/authorization middleware, and apply rate limiting on public/auth routes.
