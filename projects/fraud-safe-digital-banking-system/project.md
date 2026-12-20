## What Problem It Solves

Distributed banking transfers cannot rely on single-database ACID transactions or brittle synchronous REST chains. Partial failures between balance reservation, payment capture, and customer notification can corrupt ledgers, while slow fraud checks block high-throughput payments.

## How It Solves It

- Coordinates multi-service fund transfers using **Saga orchestration over gRPC**, avoiding distributed 2PC locks.
- Decouples risk evaluation by streaming transactions through **Apache Kafka (KRaft)** to a dedicated **`fraud-detection`** service.
- Isolates customer notifications behind **RabbitMQ (AMQP)** so SMTP or alert failures never roll back completed transfers.
- Protects every service boundary with **Resilience4j circuit breakers**, **Spring Retry**, **RSA JWT issuance**, and **OAuth2 resource servers**.

## How It Is Designed

Follows a database-per-service Spring Cloud microservices topology (`PostgreSQL 18`, `Redis 8`, `Kafka`, `RabbitMQ 4`), fronted by `api-gateway` and supported by centralized config, Eureka discovery, and an optional AI layer (`server/bank-mcp` + `client/help-desk`).

### Architecture Diagram

```text
                           Client / Help-Desk / AI Agent
                                        │
              ┌─────────────────────────┴──────────────────────────┐
              ▼                                                    ▼
   ┌───────────────────────┐                           ┌───────────────────────┐
   │  api-gateway (:8080)  │                           │   bank-mcp (SpringAI) │
   │ Routing & Rate Limit  │                           │ OAuth2 Protected MCP  │
   └──────────┬────────────┘                           └──────────┬────────────┘
              │  (Eureka :8761 + Config Server :8888)             │
     ┌────────┼──────────────┬────────────────┐                   │
     ▼        ▼              ▼                ▼                   │
┌────────┐┌──────────┐┌──────────────┐┌───────────────┐           │
│  user  ││ account  ││ transaction  ││    payment    │◄──────────┘
│ (:8081)││ (:8082)  ││   (:8083)    ││    (:8085)    │
│RSA JWT ││ Ledgers  ││ Saga + gRPC  ││ Orders & Pay  │
└───┬────┘└────▲─────┘└──┬───────┬───┘└───────┬───────┘
    │          └─────────┘       │            │
    │         gRPC Reserve       │ Kafka      │ RabbitMQ
    │         & Compensate       ▼            ▼
    │                  ┌──────────────┐ ┌──────────────────┐
    │                  │fraud-detect  │ │   notification   │
    │                  │   (:8084)    │ │     (:8086)      │
    │                  │ Kafka Stream │ │   AMQP Alerts    │
    │                  └──────────────┘ └──────────────────┘
    ▼
┌──────────────────────────────────────────────────────────┐
│  Infra: PostgreSQL 18 (per-service DBs) │ Redis 8 │ KRaft│
└──────────────────────────────────────────────────────────┘
```

### Services Overview

| Service | Port | Responsibility |
| :--- | :--- | :--- |
| `config-server` | `8888` | Centralized external configuration server |
| `service-registry` | `8761` | Netflix Eureka service discovery |
| `api-gateway` | `8080` | Edge routing, rate limiting & public ingress |
| `user-service` | `8081` | Authentication, RSA JWT issuance & profiles |
| `account-service` | `8082` | Account balance ledgers & reservations |
| `transaction-service` | `8083` | Distributed Saga orchestration & gRPC |
| `fraud-detection` | `8084` | Real-time transaction fraud scoring via Kafka |
| `payment-service` | `8085` | Payment processing & merchant orders |
| `notification-service` | `8086` | Event-driven notifications over AMQP / RabbitMQ |

## Key Features

- 9 domain microservices + shared `library/security` and `library/utility` modules
- Protobuf + gRPC contract between Saga orchestrator and account ledger service
- Docker Compose infrastructure provisioning multi-DB Postgres, Redis, RabbitMQ, Kafka & Kafka UI
- Companion MCP server (`server/bank-mcp`) and help-desk client (`client/help-desk`)
- Flyway migrations, OpenAPI/Swagger UI on core services, and Actuator health checks