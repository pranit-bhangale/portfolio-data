## What Problem It Solves

Ad-hoc private chat often suffers from four issues: mandatory account/email onboarding, plaintext messages sitting in relational tables, abandoned rooms lingering forever, and brittle WebSocket + TLS reverse proxy configuration.

## How It Solves It

- Removes sign-up friction with **display-name-only ephemeral rooms** accessible via UUID or a 6-digit join code.
- Encrypts every persisted message transparently with **AES-256-GCM** via a JPA `AttributeConverter` before insertion into PostgreSQL.
- Streams messages, presence updates, and transient typing indicators (without DB writes) over **STOMP WebSockets** powered by **Java 25 Virtual Threads**.
- Cleans up stale unclosed rooms (>24h TTL) and purges closed room history (>15 days) automatically via a scheduled job.

## How It Is Designed

Deployed as a **4-container isolated Docker network** behind an **Nginx 1.27 TLS gateway** that terminates HTTP/2 + TLS 1.2/1.3 (auto-generating a fallback self-signed cert if none is mounted) and routes `/api`, `/chat/websocket`, and SPA traffic.

### Architecture Diagram

```text
                       Client / Browser (HTTPS / WSS)
                                     │
                                     ▼
               ┌──────────────────────────────────────────┐
               │   Container 1: Nginx Gateway (:80/:443)  │
               │ • HTTP->HTTPS 301 │ HTTP/2 + TLS 1.2/1.3 │
               │ • /chat/websocket STOMP Upgrade Proxy    │
               └──────────┬────────────────────┬──────────┘
            /api, /chat   │                    │  / (SPA)
                          ▼                    ▼
     ┌──────────────────────────────┐  ┌──────────────────────────────┐
     │ Container 2: Backend (:8080) │  │ Container 3: Frontend (:3000)│
     │ • Spring Boot 4.1.2 / Java25 │  │ • Node 22 Alpine + serve     │
     │ • Virtual Threads + STOMP    │  │ • React 19 + TS + Tailwind   │
     │ • AES-256-GCM Converter      │  │ • Live Health Status Pill    │
     │ • Room Cleanup Scheduler     │  │                              │
     └──────────────┬───────────────┘  └──────────────────────────────┘
                    │ JDBC :5432 (HikariCP)
                    ▼
     ┌──────────────────────────────┐
     │  Container 4: PostgreSQL 16  │
     │  • Flyway V1 Migrations      │
     │  • Encrypted Message Storage │
     └──────────────────────────────┘
```

### Key Features

- Zero-email onboarding with idempotent membership on browser refresh
- Dual room identifiers: UUID + 6-digit code
- Owner-only room close (`403 Forbidden` for non-owners) with synchronized 5-second UI countdown
- STOMP topics: `/topic/room/{id}`, `/topic/room/{id}/presence`, and `/user/queue/errors`
- Keyset-paginated message history (`cursor`, `limit`, `direction`)
- Automated TTL & retention cleanup backed by composite index `idx_chat_rooms_status_created`