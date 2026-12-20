## What Problem It Solves

Booting 8–10 local Spring Boot microservices simultaneously in separate terminals spikes laptop CPU/RAM and triggers startup failures when downstream services start before Config Server or Eureka are ready.

## How It Solves It

- Launches native host processes strictly in **`service.yaml` order (`1 -> N`)** without Docker overhead.
- Waits for both **TCP port** and **HTTP Actuator `health_url`** before advancing, separated by an animated **10-second cooldown barrier**.
- Tears down services in **reverse order (`N -> 1`)**, killing full child process trees cleanly.

## How It Is Designed

```text
  service.yaml ──► Service Manager (Python + Rich TUI)
                         │
   Start (1 -> N):       │  1. config-server -> Health Gate -> 10s Cooldown
                         │  2. eureka        -> Health Gate -> 10s Cooldown
                         │  3. core services -> Health Gate -> 10s Cooldown
                         │  4. api-gateway   -> Live Status Table
                         │
   Stop  (N -> 1):       └─ Reverse teardown (taskkill /T /F or POSIX PGID)
```

## Key Features

- Commands: `start`, `stop`, `restart`, `status`/`ps`, `logs`, `config`, `ui`
- Interactive single/multi-service color-coded log streaming
- Zero Docker dependency; runs `gradlew.bat bootRun`, `python`, `node`, etc.