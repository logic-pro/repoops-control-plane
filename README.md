# RepoOps Control Plane

Desktop app for orchestrating AI agent sessions on VMs with secure worktree management, job routing, and live streaming.

## Architecture

```
┌─────────────────────────────────────────────────┐
│  Desktop App (Tauri 2.0 + React/TypeScript)     │
│  ┌──────────┐ ┌──────────┐ ┌────────────────┐  │
│  │ Sessions  │ │   Jobs   │ │ Command Finder │  │
│  │ Terminal  │ │Dashboard │ │  (Snippets DB) │  │
│  └────┬─────┘ └────┬─────┘ └───────┬────────┘  │
│       │             │               │            │
│       └─────────────┼───────────────┘            │
│                     │ WS + REST (mTLS/Token)     │
└─────────────────────┼───────────────────────────-┘
                      │
        ┌─────────────▼──────────────┐
        │    Router/Broker (:8080)   │  ← Agents VM / Remote Server
        │  ┌───────┐ ┌───────────┐  │
        │  │ Auth  │ │ Rate Gov  │  │
        │  └───┬───┘ └─────┬─────┘  │
        ├──────┼────────────┼────────┤
        │      ▼            ▼        │
        │  ┌────────┐ ┌──────────┐  │
        │  │Runnerd │ │Worktreed │  │
        │  │(PTY/   │ │(Mirrors/ │  │
        │  │Docker) │ │Worktrees)│  │
        │  └────────┘ └──────────┘  │
        │  ┌────────┐ ┌──────────┐  │
        │  │GitOps  │ │ Ledger   │  │
        │  │(Policy)│ │(SQLite)  │  │
        │  └────────┘ └──────────┘  │
        │  ┌────────┐ ┌──────────┐  │
        │  │GitHubd │ │Snippets  │  │
        │  │(Webhks)│ │(Search)  │  │
        │  └────────┘ └──────────┘  │
        └────────────────────────────┘
```

## Tech Stack (per-service best fit)

| Service | Language | Why |
|---------|----------|-----|
| **Desktop** | Tauri 2.0 (Rust + React/TS) | Native perf, small binary, secure IPC |
| **Router** | Go | High-perf HTTP/WS, single binary, great concurrency |
| **Runnerd** | Go | PTY/process mgmt, Docker SDK native |
| **Worktreed** | Go | Git operations, filesystem, concurrency |
| **GitOps** | Go | Git CLI wrapper, policy enforcement |
| **Ledger** | Go (SQLite via CGo) | Append-only, embedded, fast |
| **GitHubd** | Go | Webhook handling, GitHub API client |
| **Snippets** | Rust (in Desktop) + Go (server) | Fast local search + remote sync |
| **packages/common** | Go (shared lib) + TS (Desktop types) | Shared types, config models |
| **packages/sdk** | TypeScript | Desktop client SDK |

## Security Model

- **Transport**: mTLS between Desktop ↔ VM (Tailscale as overlay, WireGuard fallback)
- **Auth**: API token (MVP) → mTLS client certs (Phase 3)
- **Isolation**: Docker containers per session, scoped filesystem access
- **Policy**: Capability profiles (planner_safe, executor_safe, qa_safe)
- **Audit**: Append-only ledger, hash-chained events
- **Secrets**: Never in config, never accessible to agents, vault integration later

## Quick Start

```bash
# On Agents VM
docker compose -f deploy/docker-compose.yml up

# Desktop
cd desktop && npm run tauri dev
```

## Phases

- **Phase 0**: Foundation (repo scaffold, config, ledger, router skeleton, desktop shell)
- **Phase 1**: Session Control (worktrees, PTY runner, live streaming, desktop terminal)
- **Phase 2**: Jobs + GitHub (job state machine, webhooks, PR flow)
- **Phase 3**: Safety + Observability (capability profiles, approvals, dashboards)
- **Phase 4**: Scale (multi-cluster, model routing, arbitration, resource governor)
