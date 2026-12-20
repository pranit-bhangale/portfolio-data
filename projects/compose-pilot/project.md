## What Problem It Solves

Running `docker compose up -d --build` across multi-service repos wastes time rebuilding untouched services, hides container startup failures behind raw logs, and turns cleanup or registry pushes into repetitive, OS-specific scripts.

## How It Solves It

- Computes **deterministic SHA-256 checksums** across resolved Compose config, `.env` files, Dockerfiles, and build contexts—ignoring churn folders (`.git`, `node_modules`, `build`, `target`, `.venv`, `__pycache__`).
- Writes checksum caches **atomically** (temp file + rename) so aborted runs never corrupt state.
- Triggers `build` and `--force-recreate` **only for dirty services**, leaving clean containers running.
- Monitors container health live in a **Rich TUI** and automatically dumps the last 25 lines of logs when any service fails.

## How It Is Designed

Structured as a strictly typed **Python (3.10–3.14)** PEP 517/518/621 package with a supervisory `LifecycleController` delegating to focused modules (`ConfigMgr`, `Hasher`, `HealthMon`, `RegMgr`, `Cleaner`) over `docker compose` subprocesses.

### Architecture & Lifecycle Diagram

```text
    Developer / CI ──► compose-pilot CLI / Rich TUI
                              │
                              ▼
                  ┌───────────────────────┐
                  │  LifecycleController  │
                  │  • Config Discovery   │
                  │  • SHA-256 Hasher     │◄── .project_cache/*.hash
                  │  • Health Monitor     │
                  │  • Registry Manager   │
                  │  • Safe Cleaner       │
                  └───────────┬───────────┘
                              ▼
         ┌─────────────────────────────────────────┐
         │   docker compose start State Machine    │
         │  Check Daemon -> Inspect -> Hash Diff   │
         │       ├── Dirty -> Build & Recreate     │
         │       └── Clean -> Keep Running         │
         │  [Optional --push] -> Tag & Push GHCR   │
         │  Poll Health:                           │
         │       ├── Healthy -> Endpoints Table    │
         │       └── Failed  -> Dump Last 25 Logs  │
         └─────────────────────────────────────────┘
```

## Key Features

- Commands: `start`, `stop`, `restart`, `recreate`, `push`, `live-logs`, `status`, `config`, `clean`, `ui`
- Single-key TUI dashboard (`[s]`, `[r]`, `[x]`, `[d]`, `[c]`, `[h]`, `[q]`)
- Registry push with Git SHA / `latest` tags, `--dry-run`, and interactive `docker login` retry
- Cross-platform invocation (PowerShell, CMD, Bash on Windows/Linux/macOS)
- 24 passing unit & integration tests across CLI, config, hasher, health, cleaner, and registry