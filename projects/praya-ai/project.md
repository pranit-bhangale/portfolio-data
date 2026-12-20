## What Problem It Solves

Public personal AI assistants break down in three common ways: **LLM hallucinations** when overloaded with raw specs, **prompt injection / secret leakage** from untrusted queries, and **quota abuse** when requests are unthrottled.

## How It Solves It

- Uses **two-tier progressive tooling**: Tier 1 returns compact summaries so the model routes accurately; Tier 2 fetches deep technical specs only when explicitly needed.
- Filters requests and responses through **multi-phase regex/keyword guardrails** targeting prompt injection, jailbreaks, PII/secret leaks, and system-prompt extraction.
- Enforces **dual sliding-window rate limits** (IP: `20 req/60s`, session: `5 req/15s`) with fair locking.
- Streams responses token-by-token over **Server-Sent Events (SSE)** with live tool status (`STARTED`, `COMPLETED`).

## How It Is Designed

Built on **Java 25 (Virtual Threads)**, **Spring Boot**, **Spring AI**, and **Project Reactor**, backed by standalone `docs/HLD.md` (threat model & data flow) and `docs/LLD.md` (class diagrams, concurrency algorithms & API contracts).

### Request Pipeline Diagram

```text
          Client Query (HTTP / SSE)
                      │
                      ▼
       ┌──────────────────────────────┐
       │   1. Layered Rate Limiter    │
       │  IP: 20/60s │ Session: 5/15s │
       └──────────────┬───────────────┘
                      ▼
       ┌──────────────────────────────┐
       │   2. Input Guardrail Phase   │
       │  Injection / Jailbreak Check │
       └──────────────┬───────────────┘
                      ▼
       ┌──────────────────────────────┐
       │  3. Spring AI Agent Runtime  │
       │   (Java 25 Virtual Threads)  │
       │  ┌────────────────────────┐  │
       │  │ Tier 1: Summary Tools  │  │
       │  │ Tier 2: Deep Spec Tools│  │
       │  └────────────────────────┘  │
       └──────────────┬───────────────┘
                      ▼
       ┌──────────────────────────────┐
       │  4. Output Guardrail Phase   │
       │   PII / Secret / Leak Filter │
       └──────────────┬───────────────┘
                      ▼
       SSE Stream: Tokens + Tool Events (STARTED / COMPLETED)
```

## Key Features

- Two-tier progressive disclosure tool pattern reducing hallucinations & token usage
- Multi-phase input/output safety guardrails
- Fair sliding-window rate limiting at IP and session scope
- Reactive token streaming with tool lifecycle observability
- Full HLD and LLD documentation included in repository