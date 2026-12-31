<div align="center">

# Onur Gökcekoca

**Full-Stack Developer · React / Next.js · Node.js · .NET**

2.5+ years building production frontends for B2B and B2C travel products, on top of a QA engineering background.
Now building backends end to end in Node.js and .NET, through agentic engineering harnesses that keep AI-written code verifiable.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-onurgokcekoca-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/onurgokcekoca)
[![Email](https://img.shields.io/badge/Email-onurgokcekoca1%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:onurgokcekoca1@gmail.com)

</div>

## Projects

### [SeatRush](https://github.com/onurgokcekoca/seatrush) · Node.js, TypeScript

An event ticketing platform built around one moment: tickets go on sale and thousands of people go for the same seats.

- **A seat is never sold twice.** PostgreSQL is the single source of truth: seats are locked in a fixed order and changed by conditional updates, with CHECK constraints and a partial unique index as the last line of defense
- **Holds expire safely.** Five-minute holds are released by delayed BullMQ jobs and a sweeper, and a late job cannot free a seat that already has a new owner
- **Virtual waiting room.** Redis sorted-set queue, atomic Lua admission, signed admission tokens and live queue position over Server-Sent Events
- **Transactional outbox** with idempotent workers, so a seat change and its event are saved together or not at all
- **Live seat map.** Outbox → Redis Streams → Server-Sent Events, resumable with `Last-Event-ID`
- **Idempotent orders and payments** through an `Idempotency-Key` header
- Express 5 and Prisma API, BullMQ worker and a React + Vite frontend in one pnpm monorepo

| Burst scenario                       | Result                              | p95     |
| ------------------------------------ | ----------------------------------- | ------- |
| 1,000 parallel requests → 1 seat     | exactly 1 reservation, 999 rejected | 1998 ms |
| 100 parallel requests → 10 seats     | exactly 10 reservations             | 165 ms  |
| 1,000 users joining the waiting room | no duplicate entries                | 309 ms  |

<sub>One API process against real PostgreSQL 16 and Redis 7. These measure correctness under burst load, not capacity.</sub>

### [ReserveFlow](https://github.com/onurgokcekoca/ReserveFlow) · C#, .NET 10

A hotel search, booking, payment and inventory platform built as a modular monolith: Identity, Catalog, Pricing, Booking,
Payments, Notifications and Search modules, each with its own PostgreSQL schema and DbContext. No cross-schema joins or
foreign keys, and layer dependencies are enforced by architecture tests in CI.

- **Zero overbooking.** Per-night inventory counters in PostgreSQL instead of distributed locks; multi-night bookings take row locks in a deterministic order (`SELECT ... FOR UPDATE`) and roll back if any night is short
- **Proven under load.** 100 concurrent hold requests for 3 remaining rooms, repeated 20 times: exactly 3 holds, 97 `409` responses and no server errors on every run
- **Payments as a state machine.** Authorization → pending capture → capture → confirmed booking, with provider calls kept outside database transactions, a mandatory `Idempotency-Key` and worker-based reconciliation for uncertain captures
- **Late results are handled.** An authorization that arrives after a hold expires is voided, a late capture is refunded idempotently
- **Reliable messaging.** Transactional outbox to RabbitMQ, inbox for idempotent consumers, retries and dead-letter queues
- Elasticsearch search with autocomplete, Redis caching and rate limiting, cookie authentication with CSRF protection
- xUnit, Testcontainers, Playwright and k6 for tests; OpenTelemetry and Grafana for tracing

## Agentic engineering

Both projects were developed through harnesses I designed, so that work produced by AI agents can be checked rather than trusted.

- **Orchestrator and specialists.** Claude Code as orchestrator with 10 specialist subagents (architect, backend, frontend, database, QA, Playwright, DevOps, security, documentation and more) and task-scoped skills, so each agent loads only the context it needs
- **Independent review.** OpenAI Codex CLI runs as a read-only reviewer from a different model family, and findings must cite file, line and reproduction evidence
- **Deterministic gates.** Scope, typecheck, lint and tests are scripts and hooks, not prompts; a persistent task state machine tracks every task
- **Parallel work in isolation.** Independent modules are built in separate Git worktrees, with out-of-scope file changes caught by hooks
- **Humans decide.** Architecture decisions, risk acceptance and phase transitions stay with me, recorded as ADRs
- The harnesses are tested like product code: 84 tests in SeatRush, 47 in ReserveFlow

## How I build

The same habits in both stacks:

- **The database is the source of truth.** Caches, queues and realtime channels are signals that can be lost and rebuilt.
- **Concurrency is explicit.** Row locks in a fixed order and conditional writes, a 409 on conflict, never "it probably won't happen".
- **Slow or fallible work leaves the request.** It goes through an outbox to a worker that can retry it.
- **Retries are safe.** Idempotency keys on the way in, idempotent consumers on the way out.
- **Tests hit a real database,** not a mock, and concurrency claims come with a load test.

## Tech stack

| Area               | Tools                                                                         |
| ------------------ | ----------------------------------------------------------------------------- |
| **Backend**        | Node.js · Express · TypeScript · C# · ASP.NET Core · REST · OpenAPI           |
| **Data**           | PostgreSQL · Prisma · EF Core · Redis · Elasticsearch                         |
| **Messaging**      | BullMQ · Redis Streams · RabbitMQ · Server-Sent Events · Outbox / Inbox       |
| **Frontend**       | React · Next.js · Vite · Tailwind CSS · React Hook Form · Zod                 |
| **Architecture**   | Modular Monolith · Clean Architecture · DDD · CQRS                            |
| **Testing**        | Vitest · xUnit · Testcontainers · Playwright · k6                             |
| **Infrastructure** | Docker · Docker Compose · GitHub Actions · OpenTelemetry · Grafana            |
| **AI tooling**     | Claude Code · OpenAI Codex CLI · Cursor                                       |

## Experience

**Bizigo** · Frontend Developer (2024–2026) · Test Engineer (2022–2023)

Booking, checkout and account journeys for Turkish Airlines Holidays, VakıfBank MilPlus and Bizigo.
Led core parts of migrating a 120+ page Angular back-office to Next.js.

<div align="center">
<sub>Open to Backend / Full-Stack roles · Istanbul</sub>
</div>
