## What Problem It Solves

During development or inside smaller microservices, teams often just want immediate visibility into API traffic and diagnostics—without deploying heavy external stacks like Prometheus, Grafana, or ELK.

## How It Solves It

- Packages core instrumentation, Spring Boot auto-configuration, and a **compiled React 19 web dashboard** inside a single Maven starter dependency (`io.github.pranit:api-observability-starter`).
- Keeps runtime internals cleanly decoupled from auto-configuration and UI assets so client apps get observability by adding one dependency and optional YAML overrides.

## How It Is Designed

Uses a 5-module Maven build targeting **Java 25** and **Spring Boot 4.1.1**, with a companion **React 19 + TypeScript + Vite 8** UI module and a working example app.

### Architecture Diagram

```text
          ┌───────────────────────────────────────────────┐
          │        Host Spring Boot 4 Application         │
          │    (e.g. api-observability-example)           │
          └──────────────────────┬────────────────────────┘
                                 │ Single Maven dependency
                                 ▼
          ┌───────────────────────────────────────────────┐
          │          api-observability-starter            │
          └───┬──────────────────┬────────────────────┬───┘
              ▼                  ▼                    ▼
┌─────────────────────┐┌────────────────────┐┌────────────────────┐
│api-observability-   ││api-observability-  ││api-observability-  │
│        core         ││   autoconfigure    ││        ui          │
│Models & Instrument. ││Spring AutoConfig & ││React 19 + TS +     │
│                     ││YAML Properties     ││Vite 8 Dashboard    │
└─────────────────────┘└────────────────────┘└────────────────────┘
```

### Module Structure

| Module | Role |
| :--- | :--- |
| `api-observability-core` | Core instrumentation logic and data models |
| `api-observability-ui` | React 19 + TypeScript + Vite 8 dashboard frontend |
| `api-observability-autoconfigure` | Spring Boot auto-configuration & YAML configuration docs (`YAML.md`) |
| `api-observability-starter` | Single starter dependency for client applications |
| `api-observability-example` | Reference Spring Boot integration app |

## Key Features

- Zero-infrastructure drop-in observability starter
- Embedded React 19 / TypeScript dashboard packaged in Maven
- Clean separation between core, UI, auto-configuration, and starter artifacts
- Apache 2.0 licensed library layout under `io.github.pranit`