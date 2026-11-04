<div align="center">

# Hi, I'm Onur 👋

**Full-Stack Developer · React / Next.js · ASP.NET Core**

2.5+ years building production frontends for B2B and B2C travel products, on top of a QA engineering background.
Now building .NET backends end to end: API design, data consistency, background processing and tests.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-onurgokcekoca-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/onurgokcekoca)
[![Email](https://img.shields.io/badge/Email-onurgokcekoca1%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:onurgokcekoca1@gmail.com)

</div>

## 🛠️ Tech stack

| Area | Tools |
|---|---|
| **Backend** | C# · .NET · ASP.NET Core (Minimal APIs) · EF Core · PostgreSQL · REST |
| **Frontend** | TypeScript · React · Next.js · Angular · Tailwind CSS · React Hook Form · Zod |
| **Architecture** | Clean Architecture · Modular Monolith · DDD · CQRS |
| **Infrastructure** | Docker · RabbitMQ · Redis · Elasticsearch · GitHub Actions |
| **Quality** | xUnit · Testcontainers · Postman · Functional & cross-browser testing |

## 🧭 How I build things

Not a specific repo. This is the architecture I reach for in any backend or full-stack project: a modular monolith where every module is layered with Clean Architecture and talks to the others only through events or ports.

```text
Application/
│
│  ASP.NET Core · Modular Monolith · Clean Architecture · DDD · CQRS
│
├── 🖥️ Client
│   ├── Next.js + TypeScript      → SSR / CSR per page, App Router
│   ├── Feature folders           → UI, hooks and API calls kept together
│   ├── React Hook Form + Zod     → Schemas shared between forms and API contracts
│   └── Typed API client          → DTOs mirror the backend, no hand-written fetches
│
├── 🌐 API Layer
│   ├── Minimal API Endpoints     → Thin, no business logic
│   ├── Middleware                → Exception handling → ProblemDetails
│   ├── Request Validation        → FluentValidation before the handler runs
│   ├── Authentication            → JWT, policies, claims
│   └── Dependency Injection      → Each module registers itself
│
├── 📦 Business Modules
│   │
│   └── {Module}                  → One per business capability, never references another module
│       ├── Domain                → Aggregates, Value Objects, Domain Events, invariants
│       ├── Application           → Commands, Queries, Handlers, DTOs, Ports
│       ├── Infrastructure        → EF Core, own schema + DbContext, Repositories, Outbox
│       └── Endpoints             → Module's HTTP surface, mapped in the API layer
│
├── 🧩 Shared Building Blocks
│   ├── Kernel                    → Base Entity, Result<T>, Error, IDomainEvent
│   ├── Application               → ICommand, IQuery, pipeline behaviors (validation, logging, transaction)
│   └── Infrastructure            → Messaging, caching, background worker base
│
├── ⚙️ Infrastructure & Integration
│   ├── PostgreSQL                → Primary store, one schema per module
│   ├── EF Core                   → Migrations, change tracking, optimistic concurrency tokens
│   ├── Redis                     → Cache-aside for read-heavy queries, TTL + invalidation
│   ├── RabbitMQ                  → Asynchronous integration events between modules
│   ├── Outbox Pattern            → Events saved in the same transaction as the data
│   ├── Inbox Pattern             → Idempotent consumers, duplicates ignored
│   └── BackgroundService         → Publishers, consumers, time-based domain actions
│
├── 🧪 Testing
│   ├── {Module}.UnitTests        → Domain rules and handlers, no I/O
│   └── {Module}.IntegrationTests → WebApplicationFactory + Testcontainers, real PostgreSQL
│
└── 🐳 Delivery
    ├── Docker                    → Multi-stage build for the API
    ├── Docker Compose            → PostgreSQL, Redis, RabbitMQ for local development
    └── GitHub Actions            → Build, test, image on every push
```

**The rules behind it**

- Dependencies point inward only: Endpoints → Application → Domain. Infrastructure plugs in from the outside.
- Domain rules live in the domain, not in controllers or SQL.
- Reads and writes are separate paths. Queries project straight to DTOs, commands go through the aggregate.
- Concurrency is explicit: optimistic tokens, 409 on conflict, compensation instead of shared transactions.
- Anything that can fail later leaves the request and goes through the outbox to a worker with its own scope.
- Integration tests hit a real database in a container, not a mock.


## 🚀 Featured project — ReserveFlow

A hotel reservation backend built as a modular monolith: Catalog, Inventory, Booking and Search modules, each with its own schema and DbContext, talking only through application-level ports.

- Temporary booking holds across date ranges, with confirm and expire enforced as domain rules
- Optimistic concurrency mapped to HTTP 409, compensating actions for cross-module consistency
- Hosted background worker that expires stale holds and releases inventory
- Integration tests with Testcontainers and PostgreSQL

➡️ **[Explore ReserveFlow](https://github.com/onurgokcekoca/ReserveFlow)**

## 💼 Experience

**Bizigo** — Frontend Developer (2024–2026) · Test Engineer (2022–2023)
Booking, checkout and account journeys for Turkish Airlines Holidays, VakıfBank MilPlus and Bizigo. Led core parts of migrating a 120+ page Angular back-office to Next.js.

<div align="center">
<sub>Open to .NET Backend / Full-Stack roles · Istanbul</sub>
</div>
