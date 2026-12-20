# Building Production AI Agents with Spring AI

Most AI prototypes start as a single prompt sent to an LLM and a string streamed back to the browser. Moving from that demo to a production **AI agent** is rarely about finding a smarter model—it is about engineering the loop, boundaries, and safety rails around it.

The good news for Java teams is that you don't need a heavy black-box framework to build effective agents. With **Spring AI**, Java 25 virtual threads, and plain Java control flow, you can compose predictable workflows and autonomous tool-calling agents that stay testable and observable.

This post covers how to structure a Spring AI agent, which agentic patterns to reach for, and how to harden the runtime for real users.

---

## Chatbot vs. Workflow vs. Agent

Before writing any code, pick the simplest level of autonomy that solves your problem:

| Approach | Who Controls the Flow | Predictability | Best For |
| :--- | :--- | :--- | :--- |
| **Single-Call Chatbot** | Fixed (1 prompt → 1 reply) | High | Summarization, Q&A, drafting text |
| **Agentic Workflow** | Your Java code | High | Multi-step pipelines, classification, structured reviews |
| **Autonomous Agent** | The LLM (in a bounded loop) | Medium | Open-ended research, dynamic tool selection, triage |

A useful rule of thumb: **use deterministic workflows whenever the steps are known ahead of time**, and reserve autonomous loops for tasks where the next step genuinely depends on intermediate results.

---

## Anatomy of a Production Agent Runtime

A single `ChatClient.call()` is only the middle box of a real agent. Wrap it in a clear pipeline so abuse, hallucinations, and runaway tool calls never leak straight to users or downstream databases:

```text
                User Request (REST / SSE)
                            │
                            ▼
            ┌───────────────────────────────┐
            │    1. Rate Limiter & Auth     │
            │  (IP / Session sliding window)│
            └───────────────┬───────────────┘
                            ▼
            ┌───────────────────────────────┐
            │    2. Input Guardrail Phase   │
            │ Injection / Jailbreak / Size  │
            └───────────────┬───────────────┘
                            ▼
            ┌───────────────────────────────┐
            │   3. Spring AI Agent Runtime  │
            │  • ChatClient + Advisors      │
            │  • Conversation Memory        │
            │  • Tools / MCP + HITL Gate    │
            │  • Bounded Step / Token Limit │
            └───────────────┬───────────────┘
                            ▼
            ┌───────────────────────────────┐
            │   4. Output Guardrail Phase   │
            │  PII / Secret / Leak Filter   │
            └───────────────┬───────────────┘
                            ▼
       Response / SSE Stream  +  Async Turn/Span Trace
```

Every layer has one job, can be unit tested independently, and fails safely.

---

## Core Spring AI Building Blocks

Four primitives carry almost all agent logic in Spring AI:

1. **`ChatClient`:** The fluent API for prompts, system instructions, streaming (`stream()`), and typed responses.
2. **Advisors:** Interceptor-like middleware around every model call—used for conversation memory (`MessageChatMemoryAdvisor`), RAG retrieval, logging, or custom policy checks.
3. **Tools (`@Tool` or MCP):** Java methods (or remote MCP tools via `ToolCallbackProvider`) exposed to the model with typed JSON schemas.
4. **Structured Outputs (`.entity(...)`):** Maps LLM replies directly into Java `record` types so your control flow branches on real objects instead of fragile regexes.

```java
@Bean
ChatClient supportAgent(ChatClient.Builder builder, ChatMemory memory) {
    return builder
            .defaultSystem("""
                You are a billing support agent. Use tools to verify facts.
                Never guess account balances or policy dates.
                """)
            .defaultAdvisors(MessageChatMemoryAdvisor.builder(memory).build())
            .defaultTools(new BillingSummaryTools())
            .build();
}
```

### Keep Tooling Progressive

One subtle trick that sharply reduces hallucinations and token burn is **two-tier progressive tooling**:

- **Tier 1 (Summary tools):** Return compact indexes, counts, or status summaries so the model can route accurately.
- **Tier 2 (Detail tools):** Fetch full logs, policies, or raw specs only when the model explicitly drills into a specific ID.

Dumping entire records into the first tool response overwhelms the context window and degrades reasoning.

---

## Three Agentic Patterns in Plain Java

You can implement the most reliable agent patterns directly with `ChatClient` and Java records.

### 1. Routing

Classify an incoming request into a strongly typed enum or record, then dispatch it to a specialized prompt or handler:

```java
public enum Intent { BILLING, TECHNICAL, SECURITY }
public record RouteDecision(Intent intent, String reason) {}

public String handle(String userMessage) {
    RouteDecision route = routerClient.prompt()
            .user("Classify this request: " + userMessage)
            .call()
            .entity(RouteDecision.class);

    return switch (route.intent()) {
        case BILLING -> billingClient.prompt().user(userMessage).call().content();
        case TECHNICAL -> techClient.prompt().user(userMessage).call().content();
        case SECURITY -> escalateToSecurity(userMessage, route.reason());
    };
}
```

Routing keeps each specialist prompt short, focused, and easy to tune without breaking unrelated flows.

### 2. Orchestrator-Workers (with Virtual Threads)

When a task naturally decomposes into independent subtasks, let an orchestrator plan the work and run workers concurrently on **Java 25 virtual threads**:

```java
public record SubTask(String domain, String instruction) {}
public record Plan(List<SubTask> tasks) {}

public String investigate(String incident) {
    Plan plan = orchestratorClient.prompt()
            .user("Break this incident into diagnostic checks: " + incident)
            .call()
            .entity(Plan.class);

    try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
        List<Future<String>> futures = plan.tasks().stream()
                .map(task -> executor.submit(() -> runWorker(task)))
                .toList();

        String findings = futures.stream()
                .map(this::getUnchecked)
                .collect(Collectors.joining("\n---\n"));

        return synthesizerClient.prompt()
                .user("Synthesize these findings:\n" + findings)
                .call()
                .content();
    }
}
```

Because LLM calls are almost entirely I/O-bound, virtual threads give you clean parallel fan-out without reactive complexity.

### 3. Evaluator-Optimizer

When output quality matters—such as SQL generation, policy drafting, or release notes—pair a generator with a strict evaluator in a **bounded** loop:

```java
public record Review(boolean approved, String feedback) {}

public String generateWithReview(String brief) {
    String draft = "";
    String feedback = "Initial draft.";

    for (int attempt = 1; attempt <= 3; attempt++) {
        draft = generatorClient.prompt()
                .user("Brief: " + brief + "\nAddress this feedback: " + feedback)
                .call()
                .content();

        Review review = evaluatorClient.prompt()
                .user("Check accuracy, tone, and policy compliance:\n" + draft)
                .call()
                .entity(Review.class);

        if (review.approved()) {
            return draft;
        }
        feedback = review.feedback();
    }
    return draft;
}
```

Always cap the loop (`attempt <= 3`). Unbounded loops turn flaky prompts into expensive infinite retries.

---

## Production Safety: Guardrails, HITL, and Tracing

Demo agents fail in production in predictable ways. Three practices close most of the gap:

### Multi-Phase Guardrails

Validate both sides of the LLM boundary:

- **Input:** Enforce max length, strip suspicious control patterns, and detect prompt-injection or jailbreak attempts *before* spending tokens.
- **Output:** Scan generated text for leaked secrets, API keys, system-prompt fragments, or sensitive PII before sending chunks to the client.

Remember that regex and classifier guardrails are defense-in-depth, not a replacement for backend authorization.

### Human-in-the-Loop (HITL)

Read-only tools (`getInvoice`, `searchOrders`) can run autonomously. Mutating or irreversible tools (`issueRefund`, `deleteAccount`, `sendEmail`) should pause execution behind a **HITL approval gate**:

1. Record the proposed tool name and arguments in your conversation state.
2. Return a pending-approval status event to the UI (for example, over SSE).
3. Execute the tool only after an authorized user confirms.

For higher-level graph orchestration and built-in interrupt/checkpoint flows, keep an eye on the incubating **Spring AI Agent** modules—they build directly on top of `ChatClient` so your existing tools and advisors carry forward.

### Asynchronous Observability

When a turn makes four tool calls and takes six seconds, plain text logs are useless. Record structured **parent-child traces** per conversation turn:

- Latency, model name, and prompt/completion token counts
- Each tool call's name, duration, and status (`STARTED`, `COMPLETED`, `FAILED`)
- Guardrail triggers and HITL pause/resume events

Emit traces asynchronously (for example, via a message broker like Kafka into an analytics store such as ClickHouse, alongside OpenTelemetry spans) so observability never adds latency to the user's SSE stream.

---

## Key Takeaways

1. **Start deterministic:** use plain `ChatClient` workflows (routing, chaining, evaluator loops) before adopting autonomous multi-step loops.
2. **Design for Java first:** Java records with `.entity(...)` and Java 25 virtual threads make agent orchestration type-safe, parallel, and easy to debug.
3. **Bound every loop and tool surface:** cap iteration counts, enforce rate limits, and use two-tier progressive tooling to keep contexts lean.
4. **Never skip safety rails:** combine input/output guardrails with backend authorization and HITL gates for mutating tools.
5. **Trace every turn asynchronously:** you cannot fix hallucinations, latency spikes, or tool errors you cannot inspect span by span.
