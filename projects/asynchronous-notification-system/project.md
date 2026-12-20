## What Problem It Solves

Sending emails synchronously inside user-facing API calls adds SMTP latency, couples core workflows to mail-server downtime, and risks losing alerts during transient failures.

## How It Solves It

- Decouples producers from email delivery using **Spring Cloud Stream + RabbitMQ**.
- Persists notification state in **PostgreSQL** with versioned **Flyway** migrations.
- Renders HTML templates with **Thymeleaf** and verifies real broker behavior via **Testcontainers**.

## How It Is Designed

```text
  Producer / HTTP ──► Spring Cloud Function ──► RabbitMQ Broker
                                                      │
                                                      ▼
                                        ┌──────────────────────────┐
                                        │  Notification Consumer   │
                                        │ • Spring Mail + Thymeleaf│
                                        │ • Security & Actuator    │
                                        └───────┬──────────────────┘
                                                ▼
                                     PostgreSQL + Flyway History
                                    (Tested via Testcontainers)
```

## Key Features

- Event-driven Spring Cloud Stream (`spring-cloud-starter-stream-rabbit`) architecture
- PostgreSQL + JPA + Flyway durable notification tracking
- Spring Mail + Thymeleaf email templating with Spring Security
- Testcontainers RabbitMQ + Spring Cloud Stream test binder suite