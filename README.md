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

A request, from the browser to the database and back. This is the shape I aim for in every full-stack feature I ship.

```mermaid
flowchart LR
    subgraph Client["Client"]
        UI["React / Next.js<br/>SSR · forms · validation"]
    end

    subgraph API["ASP.NET Core API"]
        EP["Endpoints<br/>routing · model binding · auth"]
        APP["Application<br/>use cases · validation · ports"]
        DOM["Domain<br/>entities · rules · invariants"]
        INF["Infrastructure<br/>EF Core · adapters"]
        EP --> APP --> DOM
        APP --> INF
    end

    subgraph Data["Data & messaging"]
        PG[("PostgreSQL")]
        CACHE[("Redis")]
        MQ[("Message broker")]
    end

    subgraph Workers["Background workers"]
        BG["Hosted services<br/>expire · publish · consume"]
    end

    UI -- "HTTP / JSON" --> EP
    INF --> PG
    INF -. "cache-aside" .-> CACHE
    INF -- "outbox" --> MQ
    MQ --> BG
    BG --> PG
```

**Principles I care about**

- Domain rules live in the domain, not in controllers or SQL.
- Concurrency is handled explicitly: optimistic tokens, 409 on conflict, compensation instead of shared transactions.
- Anything that can fail later runs in a background worker with its own scope and structured logs.
- Integration tests run against a real database, not a mock.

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
