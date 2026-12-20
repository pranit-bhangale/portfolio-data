## What Problem It Solves

Multi-tenant SaaS backends often turn into tightly coupled monoliths where tenant isolation, security checks, and reporting queries bleed across packages—making them risky to change and hard to extract into services later.

## How It Solves It

- Enforces clean internal module boundaries with **Spring Modulith** while keeping single-deployment simplicity.
- Pairs **Spring Data JPA** (fast transactional CRUD) with **jOOQ** (type-safe SQL for tenant-aware/reporting queries) over **Flyway-versioned PostgreSQL**.
- Propagates trace and request context cleanly using **Micrometer Context Propagation** and **OpenTelemetry**.
- Ships a dedicated **React 19 + shadcn/ui + Recharts** admin console (`tenant-management`) for tenant operations.

## How It Is Designed

Follows a modular-monolith backend paired with a Vite 8 SPA frontend, backed by PostgreSQL and Redis via Docker Compose.

### Architecture Diagram

```text
                ┌──────────────────────────────────────┐
                │   tenant-management (React 19 SPA)   │
                │  Vite 8 │ Tailwind 4 │ shadcn/ui     │
                │  React Router 7 │ Recharts           │
                └──────────────────┬───────────────────┘
                                   │ REST / JWT (jjwt)
                                   ▼
                ┌──────────────────────────────────────┐
                │    Spring Boot 4.2 + Java 25 App     │
                │   Spring Security │ Validation       │
                │   Spring Modulith 2.2 Boundaries     │
                │  ┌──────────┬──────────┬──────────┐  │
                │  │  JPA     │   jOOQ   │  Email / │  │
                │  │  CRUD    │  Queries │ Thymeleaf│  │
                │  └──────────┴──────────┴──────────┘  │
                │   OTel │ Micrometer │ OpenAPI 3 UI   │
                └──────────┬──────────────────┬────────┘
                           │                  │
                           ▼                  ▼
                 ┌──────────────────┐ ┌──────────────┐
                 │  PostgreSQL      │ │    Redis     │
                 │  + Flyway        │ │    Cache     │
                 └──────────────────┘ └──────────────┘
```

### Tech Stack by Layer

| Layer | Technologies |
| :--- | :--- |
| Backend | Java 25, Spring Boot 4.2.0, Spring Modulith 2.2.0-M1, Spring Security, JWT (`jjwt 0.12.6`) |
| Persistence | PostgreSQL, Spring Data JPA, jOOQ, Flyway, Redis |
| Observability | OpenTelemetry, Micrometer Context Propagation, Actuator, SpringDoc OpenAPI |
| Frontend | React 19, TypeScript, Vite 8, Tailwind CSS 4, shadcn/ui, Recharts |

## Key Features

- Spring Modulith architecture with actuator and observability modules
- Hybrid JPA + jOOQ persistence layer with Flyway migrations
- JWT security, Redis integration, mail/Thymeleaf support
- Interactive React 19 + Recharts tenant management dashboard