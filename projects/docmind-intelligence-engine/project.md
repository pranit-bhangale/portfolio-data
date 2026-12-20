## What Problem It Solves

Organizations adopting AI over internal documents face two critical barriers:

1. **Multi-Tenant Data Leakage:** Mixing multiple companies' documents, chat histories, and vector embeddings in shared tables risks regulatory and privacy breaches.
2. **Naive RAG Hallucinations & Fragile Ingestion:** Splitting documents into raw text chunks strips away parent section context, while slow or failing enrichment LLM calls can break document uploads and stall user queries.

## How It Solves It

- **Strict Schema-per-Tenant Isolation:** Routes every tenant to its own PostgreSQL 18 schema (`tenant_<company_code>`) via Hibernate's `MultiTenantConnectionProviderImpl` (`SET search_path TO tenant_<name>, auth;`), automatically provisioned and migrated asynchronously by Flyway upon owner approval.
- **Fault-Tolerant Semantic Chunk Enrichment (`DocumentEnricher`):** Uses an LLM on Java 25 virtual threads to prepend section headers, summaries, and semantic tags before embedding—guarded by a concurrency semaphore (`8`), token-bucket rate limiter (`10 req/s`), 30s timeout, and a circuit breaker that transparently falls back to raw chunks so uploads never fail.
- **Concurrency-Safe Tenant Context:** Bridges `ThreadLocal` tenant context across Java 25 virtual threads (`TaskDecorator`) and long-lived WebFlux SSE streams (`Micrometer ContextRegistry` + `Hooks.enableAutomaticContextPropagation()`).
- **Grounded Streaming RAG:** Rewrites user queries, retrieves relevant Qdrant vectors (`cosine >= 0.70`, `candidate-k: 20`, `top-k: 5`), injects Redis conversation memory, and streams answers token-by-token over SSE with clickable source citations and similarity scores.
- **Hardened Asymmetric Auth:** Signs 15m access / 24h refresh JWTs with **RSA-2048 (RS256)** delivered exclusively via `HttpOnly`, `SameSite=Lax` cookies, with instant logout revocation in Redis (`JTI` blacklist).

## How It Is Designed

Built as a high-performance modular monolith orchestrated across **6 containers** behind an Nginx TLS gateway, accompanied by a 1,800+ line `deploy.sh` controller featuring SHA-256 directory change-detection builds and exponential health polling.

### High-Level System Architecture

```text
                    React 19 Frontend (Vite 8 + Tailwind v4)
                                       │
                                       │ HTTPS / Server-Sent Events (SSE)
                                       ▼
                        ┌─────────────────────────────┐
                        │   docmind-nginx (:80/:443)  │
                        │ Reverse Proxy & SSL Term    │
                        └──────────────┬──────────────┘
                                       ▼
                        ┌─────────────────────────────┐
                        │   DocMind Backend (:8080)   │
                        │ Java 25 + Spring Boot 4.1.1 │
                        │ Spring AI 2.0 + RS256 Auth  │
                        └──┬───────────┬───────────┬──┘
       SET search_path     │           │ gRPC/REST │ JWT Blacklist /
       (Dynamic Schema)    ▼           ▼           ▼ Memory / OTP
             ┌──────────────────┐ ┌──────────┐ ┌──────────────┐
             │ PostgreSQL 18    │ │  Qdrant  │ │   Redis 8    │
             │ • auth (shared)  │ │ Vector DB│ │ Session/Auth │
             │ • tenant_acme    │ └────┬─────┘ └──────────────┘
             │ • tenant_globex  │      │
             └──────────────────┘      ▼
                             ┌───────────────────┐
                             │ LLM Provider APIs │
                             │ NVIDIA / OpenAI / │
                             │ Ollama (qwen3.5)  │
                             └───────────────────┘
```

### Document Enrichment Resilience Pipeline

```text
  Raw Chunk (Apache Tika / PDF Reader)
             │
             ▼
  ┌─────────────────────────┐
  │ Within 800-char Budget? ├── NO  ──► Index Raw Chunk
  └───────────┬─────────────┘
              │ YES (Semaphore: max 8, Rate Limit: 10 req/s)
              ▼
  ┌─────────────────────────┐
  │  LLM Metadata Enricher  │ ──► Adds Section Title, Summary & Tags
  └───────────┬─────────────┘
        (Exception?)
          ├── YES ──► Circuit Breaker (5 failures / 30s open) ──► Raw Chunk
          └── NO  ──► Embed Enriched Text ──► Qdrant Vector Store
```

### Infrastructure & Services

| Container | Technology | Host Port | Role |
| :--- | :--- | :--- | :--- |
| `docmind-nginx` | Nginx Alpine | `80`, `443` | Reverse proxy, SPA routing & TLS termination |
| `docmind-frontend` | React 19 + Vite 8 + Tailwind v4 | `5173` | Dark/light workspace, streaming chat & citation inspector |
| `docmind-backend` | Java 25 + Spring Boot 4.1.1 | `8080` | Multi-tenant APIs, RS256 auth, enrichment & SSE RAG |
| `docmind-db` | PostgreSQL 18 Alpine | `5434` | `auth` shared schema + isolated `tenant_*` schemas |
| `docmind-vector` | Qdrant | `6333` | Cosine similarity vector search with tenant filters |
| `docmind-redis` | Redis 8 Alpine | `6379` | Refresh tokens, JWT blacklist, OTP vault & chat memory |

## Key Features

- **Dynamic Schema Multi-Tenancy:** Automated async tenant onboarding (`PENDING -> PROVISIONING -> APPROVED`) with Flyway migrations and activation email.
- **Universal Document Ingestion:** Parses PDF, DOCX, Markdown, and TXT via Apache Tika and Spring AI PDF readers.
- **3-Tier RBAC:** `ROLE_OWNER` (platform dashboard & approvals), `ROLE_ADMIN` (tenant users & settings), and `ROLE_USER` (uploads & RAG chat).
- **Provider-Agnostic LLM Strategy:** Switch between NVIDIA NIM (`nemotron-3.5-lightning`), OpenAI (`gpt-4o`, `gpt-oss`), and Ollama (`qwen3.5`).
- **Grounded Citations Inspector:** Click any citation to inspect the exact source chunk excerpt, page number, and similarity score.
- **Production CLI (`deploy.sh`):** Smart SHA-256 incremental rebuilds, health polling, registry tagging/push, and live colored log streaming.