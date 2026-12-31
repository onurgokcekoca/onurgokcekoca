<div align="center">

# Onur Gökcekoca

**Full-Stack Developer · React / Next.js · Node.js · .NET**

2.5+ years building production frontends for B2B and B2C travel products, on top of a QA engineering background.
Now building backends end to end in Node.js and .NET, with AI agents working inside an engineering process I design.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-onurgokcekoca-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/onurgokcekoca)
[![Email](https://img.shields.io/badge/Email-onurgokcekoca1%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:onurgokcekoca1@gmail.com)

</div>

## What I work on

- **Frontend:** React and Next.js applications with TypeScript, from component architecture to checkout flows
- **Backend:** reservation and payment systems where data must stay consistent under concurrent load
- **Agentic engineering:** harnesses that let AI agents write code while scripts, tests and an independent reviewer decide what gets in

## Projects

| Project                                                    | Stack                | What it is                                                                        |
| ---------------------------------------------------------- | -------------------- | --------------------------------------------------------------------------------- |
| **[SeatRush](https://github.com/onurgokcekoca/seatrush)**       | Node.js · TypeScript | Event ticketing platform for high-demand sales: no seat is ever sold twice        |
| **[ReserveFlow](https://github.com/onurgokcekoca/ReserveFlow)** | C# · .NET            | Hotel search, booking and payment platform built as a modular monolith            |

Details, architecture and measurements are in each repository.

## How I work with AI agents

I don't hand a project to a single chat window. Agents get scoped tasks, deterministic checks decide whether their work
passes, a different model reviews it, and the decisions that matter stay with me.

```mermaid
flowchart LR
    H([Human]) -- "goals, approvals, risk decisions" --> O["Orchestrator<br/>Claude Code"]
    O -- "scoped tasks" --> S["Specialist subagents<br/>architect, backend, frontend<br/>database, QA, security"]
    S -- "changes" --> G{{"Quality gates<br/>scope, typecheck, lint, tests"}}
    G -- "pass" --> R["Independent reviewer<br/>Codex CLI, read-only"]
    R -- "approved" --> D([Done])
    G -. "fail" .-> O
    R -. "findings" .-> O
    O -. "escalation" .-> H
```

- **Specialists, not one generalist.** Each subagent has a role and loads only the context its task needs.
- **Checks are scripts, not prompts.** Scope, types, lint and tests either pass or they don't.
- **The author doesn't approve its own work.** Review comes from a different model with read-only access.
- **State survives the session.** Tasks, decisions and review results live in the repository, not in a chat history.

## How I build

- **The database is the source of truth.** Caches, queues and realtime channels are signals that can be lost and rebuilt.
- **Concurrency is explicit.** Locks and conditional writes, a 409 on conflict, never "it probably won't happen".
- **Slow or fallible work leaves the request.** It goes through an outbox to a worker that can retry it.
- **Retries are safe.** Idempotency keys on the way in, idempotent consumers on the way out.
- **Tests hit a real database,** not a mock.

## Tech stack

| Area               | Tools                                                                         |
| ------------------ | ----------------------------------------------------------------------------- |
| **Frontend**       | React · Next.js · TypeScript · Vite · Tailwind CSS                            |
| **Backend**        | Node.js · Express · C# · ASP.NET Core · REST · OpenAPI                        |
| **Data**           | PostgreSQL · Prisma · EF Core · Redis · Elasticsearch                         |
| **Messaging**      | BullMQ · Redis Streams · RabbitMQ · Server-Sent Events · Outbox pattern       |
| **Architecture**   | Modular Monolith · Clean Architecture · DDD · CQRS                            |
| **Testing**        | Vitest · xUnit · Testcontainers · Playwright · k6                             |
| **Infrastructure** | Docker · Docker Compose · GitHub Actions · OpenTelemetry                      |
| **AI tooling**     | Claude Code · OpenAI Codex CLI · Cursor                                       |

## Experience

**Bizigo** · Frontend Developer (2024–2026) · Test Engineer (2022–2023)

Booking, checkout and account journeys for Turkish Airlines Holidays, VakıfBank MilPlus and Bizigo.
Led core parts of migrating a 120+ page Angular back-office to Next.js.

<div align="center">
<sub>Open to Backend / Full-Stack roles · Istanbul</sub>
</div>
