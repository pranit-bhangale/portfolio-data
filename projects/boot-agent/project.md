## What Problem It Solves

Building production AI agents goes far beyond calling an LLM API. Real deployments face **unauthenticated tool execution**, **prompt-injection risk**, **missing human approval before sensitive actions**, and **zero visibility into multi-step agent execution** across turns and tool calls.

## How It Solves It

- Separates **identity (`boot-authorization`)**, **tool execution (`boot-mcp`)**, **agent runtime (`boot-ai`)**, and **analytics (`boot-analytics`)** into isolated, audience-scoped services.
- Enforces **RS256 OAuth 2.1 JWTs** scoped per audience (`aud=boot-mcp`, `aud=boot-analytics`) so a token minted for one capability cannot be replayed against another.
- Wraps chat execution in **4-phase guardrails** and **per-conversation HITL** checks before invoking privileged tools.
- Captures turn and parent-child span traces asynchronously via **Kafka -> ClickHouse** so observability never slows down user chat latency.

## How It Is Designed

Structured as a 4-service modular platform on **Java 25**, **Spring Boot 4.2.0**, **Spring AI 2.1.0**, **Spring Security 7.2**, and **Spring Modulith 2.2.0-M1**. ClickHouse native TCP is mapped to host port `9001` to avoid colliding with `boot-authorization` on `9000`.

### Architecture Diagram

```text
                        User / Browser / Admin Client
                                      │
                                      ▼
                     ┌────────────────────────────────┐
                     │        boot-ai (:8080)         │
                     │ • Chat UI / REST / SSE         │
                     │ • 4-Phase Guardrails + HITL    │
                     │ • AOP / ThreadLocal Tracing    │
                     └──┬────────────┬─────────────┬──┘
     1. Client Creds    │            │ 2. JWT      │ 3. Async JSON Trace
        RS256 Token     │            │ (/mcp)      │
                        ▼            ▼             ▼
         ┌──────────────────┐ ┌──────────────┐ ┌───────────────────────────┐
         │boot-authorization│ │  boot-mcp    │ │   Apache Kafka (:9092)    │
         │     (:9000)      │ │   (:8081)    │ │ boot.agent.conversation.  │
         │ OAuth 2.1 / OIDC │ │@PreAuthorize │ │          traces           │
         └────────┬─────────┘ │MCP Tools/Res │ └────────────┬──────────────┘
                  │           └──────────────┘              │
         Admin JWT│(aud=boot-analytics)                     │ Consume
                  ▼                                         ▼
         ┌─────────────────────────────────────────────────────────────┐
         │                  boot-analytics (:8082)                     │
         │  • OAuth2 Resource Server (ROLE_ADMIN) + OTel + Actuator    │
         │  • GET /api/v1/analytics/summary, /conversations, /traces   │
         └─────────────────────────────┬───────────────────────────────┘
                                       ▼
                        ┌─────────────────────────────┐
                        │  ClickHouse (:8123 / :9001) │
                        │  • agent_conversation_turns │
                        │  • agent_trace_spans        │
                        └─────────────────────────────┘
```

### Services & Security Boundaries

| Service | Port | Security Model | Role |
| :--- | :--- | :--- | :--- |
| `boot-authorization` | `9000` | OAuth 2.1 / OIDC Auth Server | Issues audience-scoped RS256 JWTs (`boot-mcp`, `boot-analytics`) |
| `boot-mcp` | `8081` | Stateless Resource Server (`aud=boot-mcp`) | Hosts `@PreAuthorize`-protected MCP tools, resources & prompts |
| `boot-ai` | `8080` | Public Chat + JWT Admin API | Chat UI/REST/SSE, guardrails, HITL & trace emission |
| `boot-analytics` | `8082` | Stateless Resource Server (`aud=boot-analytics`) | Kafka consumer -> ClickHouse writer & analytics APIs |

## Key Features

- Audience-scoped RS256 JWTs via `client_credentials`
- Streamable HTTP MCP endpoint (`/mcp`) with fine-grained RBAC
- 4-phase input/output guardrails and per-conversation human-in-the-loop (HITL)
- Dual persistence for traces: local JSON logs (`logs/conversations/<id>/`) + Kafka/ClickHouse
- Built-in ClickHouse Play UI (`:8123/play`), `ch-ui` (`:5521`), and Kafka UI (`:8085`)