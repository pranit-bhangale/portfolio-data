# Spring AI MCP Client-Server Architecture

Connecting an LLM to real business systems usually starts simple: add a few `@Tool` methods inside your Spring Boot service and let the model call them. That works for one app, but breaks down quickly as soon as you have three AI apps needing the same database, ticketing, and billing tools. You end up duplicating tool wrappers, schemas, auth logic, and retry rules in every service.

The **Model Context Protocol (MCP)** solves this N×M integration problem with a single client-server contract over JSON-RPC 2.0. You expose capabilities once from an MCP server, and any compatible AI host—whether a Spring AI app, an IDE, or a CLI assistant—can discover and call them dynamically.

This post walks through how MCP's client-server architecture maps onto **Spring AI**, how to build both sides over **Streamable HTTP**, and how to secure the boundary for production.

---

## Host, Client, and Server Topology

MCP splits responsibilities across three distinct roles:

```text
┌────────────────────────────────────────────────────────┐
│                    AI Host Application                 │
│               (Spring Boot + ChatClient)               │
│                                                        │
│   ┌────────────────────┐      ┌────────────────────┐   │
│   │    MCP Client A    │      │    MCP Client B    │   │
│   └─────────┬──────────┘      └─────────┬──────────┘   │
└─────────────┼───────────────────────────┼──────────────┘
              │ 1:1 Session               │ 1:1 Session
              │ (Streamable HTTP /mcp)    │ (STDIO)
              ▼                           ▼
┌──────────────────────────┐  ┌──────────────────────────┐
│   Order MCP Server       │  │   Local Docs MCP Server  │
│  (@McpTool/@McpResource) │  │   (child OS process)     │
│  OAuth 2.1 Protected     │  │   Read-only filesystem   │
└──────────────────────────┘  └──────────────────────────┘
```

- **Host:** The user-facing AI application that owns the LLM (`ChatClient`), conversation state, guardrails, and user consent.
- **Client:** Lives inside the host and keeps a strict **1:1 session** with one MCP server. It handles protocol negotiation, tool discovery, and translates server tools into Spring AI `ToolCallback` instances.
- **Server:** An isolated process or microservice that exposes domain capabilities without knowing which LLM or prompt is calling it.

Under the hood, the MCP Java SDK separates this into three clean layers: the **Client/Server layer** (`McpClient`, `McpServer`), the **Session layer** (`McpSession` for capability negotiation and lifecycle), and the **Transport layer** (STDIO or HTTP).

---

## The Three Server Primitives

An MCP server isn't just for function calling. It exposes three complementary primitives, each controlled differently:

| Primitive | Annotation | Controlled By | Best For |
| :--- | :--- | :--- | :--- |
| **Tool** | `@McpTool` | The LLM | Executable actions with side effects or lookups (e.g., `getOrderStatus`, `createRefund`) |
| **Resource** | `@McpResource` | The Host / User | Read-only structured context fetched by URI (e.g., `policy://refund-rules`) |
| **Prompt** | `@McpPrompt` | The User / Host | Reusable prompt templates with typed arguments (e.g., `incident-triage`) |

Keeping read-only reference data in resources and reusable instructions in prompts avoids bloating the LLM's tool list with methods that only return static text.

---

## Choosing a Transport

MCP supports two practical transport models in Spring AI:

- **STDIO:** The host launches the MCP server as a local child process and exchanges JSON-RPC messages over `stdin`/`stdout`. Great for local CLI tooling and zero open ports, but it does not scale across containers or teams.
- **Streamable HTTP (`/mcp`):** The modern HTTP transport that replaces legacy dual-endpoint SSE. A single HTTP endpoint accepts JSON-RPC `POST` requests and can respond with either plain JSON or a streamed `text/event-stream` response. It works cleanly behind API gateways, load balancers, and standard Spring Security filter chains.

For backend microservices and multi-user deployments, **Streamable HTTP** is the right default.

---

## Building the MCP Server

Start with the WebMVC server starter (or `spring-ai-starter-mcp-server-webflux` if your stack is reactive):

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
</dependency>
```

Enable Streamable HTTP in `application.yml`:

```yaml
spring:
  ai:
    mcp:
      server:
        name: order-mcp-server
        version: 1.0.0
        protocol: STREAMABLE
        streamable-http:
          keep-alive-interval: 30s
```

Now expose tools, resources, and prompts as ordinary Spring beans using the `org.springframework.ai.mcp.annotation` package:

```java
@Component
public class OrderMcpCapabilities {

    private final OrderService orders;

    public OrderMcpCapabilities(OrderService orders) {
        this.orders = orders;
    }

    @McpTool(name = "get-order-status",
             description = "Look up the current fulfillment status of an order by ID")
    public OrderStatus getOrderStatus(
            @McpToolParam(description = "Order UUID") String orderId) {
        return orders.findStatus(orderId);
    }

    @McpResource(uri = "policy://refund-rules",
                 name = "Refund Policy",
                 description = "Current refund eligibility window and exceptions")
    public String refundPolicy() {
        return orders.loadRefundPolicy();
    }

    @McpPrompt(name = "dispute-summary",
               description = "Draft a concise summary for a customer order dispute")
    public String disputeSummary(
            @McpArg(name = "orderId", description = "Order UUID", required = true)
            String orderId) {
        return "Summarize the timeline, payment state, and recommended action for order "
                + orderId + ".";
    }
}
```

Spring AI scans these annotations, generates the JSON schemas for each parameter automatically, and registers them on `/mcp` when the application starts. Your `OrderService` stays plain Java with zero MCP imports.

---

## Building the MCP Client

On the AI host side, add the client starter:

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-client</artifactId>
</dependency>
```

Point it at your server over Streamable HTTP:

```yaml
spring:
  ai:
    mcp:
      client:
        name: support-ai-host
        type: SYNC
        streamable-http:
          connections:
            orders:
              url: http://order-mcp-server:8081
              endpoint: /mcp
```

Spring AI auto-configures a `ToolCallbackProvider` populated with the tools discovered from every configured connection. Inject it directly into your `ChatClient`:

```java
@Service
public class SupportAssistant {

    private final ChatClient chatClient;

    public SupportAssistant(ChatClient.Builder builder,
                            ToolCallbackProvider mcpTools) {
        this.chatClient = builder
                .defaultSystem("Answer concisely using only verified tool outputs.")
                .defaultToolCallbacks(mcpTools)
                .build();
    }

    public String ask(String question) {
        return chatClient.prompt()
                .user(question)
                .call()
                .content();
    }
}
```

When a user asks *"Where is order 9b2c…?"*, the request flow is straightforward:

1. The host sends the prompt and the discovered tool schemas to the LLM.
2. The LLM responds with a tool-call request for `get-order-status`.
3. Spring AI routes that call through the `orders` MCP client over `/mcp`.
4. The MCP server runs `getOrderStatus`, returns JSON, and the host feeds the result back to the LLM for the final answer.

The host never links against `OrderService` or its database.

---

## Securing the Boundary

An unauthenticated `/mcp` endpoint is just remote code execution wrapped in JSON-RPC. Treat an MCP server exactly like any internal resource server:

1. **Separate identity from tools.** Run an OAuth 2.1 Authorization Server (for example, Spring Authorization Server) that issues short-lived, **audience-scoped RS256 JWTs** (`aud=order-mcp`). A token minted for analytics or billing cannot be replayed against the order MCP server.
2. **Enforce RBAC per tool.** Because Streamable HTTP runs over standard Spring MVC or WebFlux filters, `@PreAuthorize` works natively on `@McpTool` methods:

```java
@PreAuthorize("hasAuthority('SCOPE_orders:read')")
@McpTool(name = "get-order-status", description = "Look up order fulfillment status")
public OrderStatus getOrderStatus(@McpToolParam(description = "Order UUID") String orderId) {
    return orders.findStatus(orderId);
}
```

3. **Keep write tools explicit.** Put mutating actions (`issue-refund`, `cancel-order`) behind narrower scopes and require human confirmation in the host before invoking them.
4. **Propagate trace context.** Attach trace IDs and user/tenant headers across the HTTP call so you can correlate every LLM turn in the host with the exact tool execution on the server.

---

## Pitfalls to Avoid

- **Exposing raw REST controllers as MCP tools.** A bloated list of 60 low-level CRUD tools confuses tool selection and burns tokens. Expose small, task-oriented capabilities with crisp descriptions.
- **Skipping timeouts and retries on the client.** A slow MCP server stalls the entire LLM turn. Configure connect/read timeouts and keep retries strictly for read-only, idempotent tools.
- **Trusting LLM-supplied user IDs.** Never accept `userId` or `tenantId` solely from tool arguments when the caller is authenticated—derive identity from the validated `SecurityContext`.
- **Mixing transport logs into `stdout` on STDIO servers.** Even one stray log line on `stdout` corrupts JSON-RPC framing; route logs to `stderr` instead.

---

## Key Takeaways

1. **Host, Client, and Server stay decoupled:** each MCP client maintains a 1:1 session with one server and bridges its capabilities into Spring AI's `ToolCallbackProvider`.
2. **Use the right primitive:** `@McpTool` for actions, `@McpResource` for read-only context, and `@McpPrompt` for reusable templates.
3. **Prefer Streamable HTTP (`/mcp`) for production services**—it plays nicely with gateways, load balancers, and Spring Security.
4. **Lock down `/mcp` with OAuth 2.1 and `@PreAuthorize`**, using audience-scoped tokens and server-derived identity.
5. **Design tools for the model, not the database:** fewer, sharper tools yield faster and far more reliable agent behavior.
