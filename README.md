<div align="center">

# Onur Gökçekoca

**Full-Stack Developer · React / Next.js · Node.js · .NET**

2.5+ years building production frontends for B2B and B2C travel products, on top of a QA engineering background.
Now building backends end to end in Node.js and .NET: API design, data consistency, background processing and tests.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-onurgokcekoca-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/onurgokcekoca)
[![Email](https://img.shields.io/badge/Email-onurgokcekoca1%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:onurgokcekoca1@gmail.com)

</div>

## Projects

### [SeatRush](https://github.com/onurgokcekoca/seatrush) · Node.js, TypeScript

An event ticketing platform built around one problem: many people clicking the same seat at the same time.

- A seat can only be held once, guaranteed by a conditional update in PostgreSQL rather than by application locks
- Five-minute holds that work like a basket, released by delayed BullMQ jobs when they expire
- Transactional outbox, so a seat change and its event are saved together or not at all
- Live seat map: outbox → Redis Streams → consumer group → Redis Pub/Sub → Server-Sent Events
- Express 5 and Prisma on the backend, a Next.js frontend to click through it

### [ReserveFlow](https://github.com/onurgokcekoca/ReserveFlow) · C#, ASP.NET Core

A hotel reservation backend built as a modular monolith: Catalog, Inventory, Booking and Search modules, each with
its own schema and DbContext, talking only through application-level ports.

- Temporary booking holds across date ranges, with confirm and expire enforced as domain rules
- Optimistic concurrency mapped to HTTP 409, compensating actions for cross-module consistency
- Hosted background worker that expires stale holds and releases inventory
- Integration tests with Testcontainers and PostgreSQL

## How I build

The same habits in both stacks:

- **The database is the source of truth.** Caches, queues and realtime channels are signals that can be lost and rebuilt.
- **Concurrency is explicit.** Conditional writes or optimistic tokens, a 409 on conflict, never "it probably won't happen".
- **Slow or fallible work leaves the request.** It goes through an outbox to a worker that can retry it.
- **Layers stay thin and in order.** Routes validate, services decide, repositories query.
- **Tests hit a real database** in a container, not a mock.

## Tech stack

| Area               | Tools                                                                         |
| ------------------ | ----------------------------------------------------------------------------- |
| **Backend**        | Node.js · Express · TypeScript · C# · ASP.NET Core · REST                     |
| **Data**           | PostgreSQL · Prisma · EF Core · Redis · Elasticsearch                         |
| **Messaging**      | BullMQ · Redis Streams · Redis Pub/Sub · RabbitMQ · Outbox pattern            |
| **Frontend**       | React · Next.js · Angular · Tailwind CSS · React Hook Form · Zod              |
| **Architecture**   | Modular Monolith · Clean Architecture · DDD · CQRS                            |
| **Infrastructure** | Docker · Docker Compose · GitHub Actions                                      |
| **Quality**        | xUnit · Testcontainers · node:test · Postman · Functional & cross-browser QA  |

## Experience

**Bizigo** · Frontend Developer (2024–2026) · Test Engineer (2022–2023)

Booking, checkout and account journeys for Turkish Airlines Holidays, VakıfBank MilPlus and Bizigo.
Led core parts of migrating a 120+ page Angular back-office to Next.js.

<div align="center">
<sub>Open to Backend / Full-Stack roles · Istanbul</sub>
</div>
