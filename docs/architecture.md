# Architecture

## Overview

RepoOps Control Plane is a **Desktop-first** system for controlling AI agent sessions running on remote VMs/servers. It prioritizes:

1. **Security** — mTLS, capability profiles, intent firewall, audit ledger
2. **Ease of use** — PowerShell/terminal integration, command snippet search, one-click job creation
3. **Remote-first** — designed to connect to any VM/server over secure tunnels
4. **Best-fit tech** — each service uses the language/runtime best suited for its workload

## Service Architecture

### Desktop (Tauri 2.0 + React/TypeScript)
- **Why Tauri**: Native performance, ~5MB binary vs ~150MB Electron, Rust backend for security-critical IPC
- **Frontend**: React + TypeScript for rich UI (terminal panels, dashboards, snippet search)
- **Local features**: Command snippet DB (SQLite via Tauri), PowerShell integration, SSH tunnel management

### Router/Broker (Go)
- Single entry point for Desktop and automation
- HTTP REST + WebSocket streaming
- API token auth (MVP) → mTLS (Phase 3)
- Rate governor and quota enforcement

### Runnerd (Go)
- Spawns agent CLI processes with PTY
- Docker container isolation (recommended)
- Streams stdout/stderr to Router via internal channel
- Accepts interactive input (keystrokes/lines)

### Worktreed (Go)
- Manages bare git mirrors and worktrees
- Ephemeral worktree creation/cleanup
- TTL-based garbage collection

### GitOps (Go)
- Policy-enforced git wrapper
- Branch protection, diff-size limits, naming conventions
- PR creation via GitHub API

### Ledger (Go + SQLite)
- Append-only event store
- Hash-chained for integrity (Phase 3)
- JSONL export for external audit tools

### GitHubd (Go)
- Webhook receiver for GitHub events
- Label-based job triggers
- PR status updates and comments

### Snippets (Rust in Desktop + Go server)
- Local command snippet search (fuzzy, tagged)
- PowerShell, Bash, Git, Docker snippets built-in
- User-defined custom snippets
- Sync across machines via server (Phase 4)

## Security Layers

```
┌─────────────────────────────────┐
│  1. Transport (mTLS/Tailscale)  │
├─────────────────────────────────┤
│  2. Auth (Token → mTLS certs)   │
├─────────────────────────────────┤
│  3. Intent Firewall             │
│     (command risk scoring)      │
├─────────────────────────────────┤
│  4. Capability Profiles         │
│     (per-role sandboxing)       │
├─────────────────────────────────┤
│  5. Container Isolation         │
│     (Docker per session)        │
├─────────────────────────────────┤
│  6. Audit Ledger                │
│     (append-only, hash-chained) │
└─────────────────────────────────┘
```

## Remote VM/Server Connectivity

Desktop connects to VMs via:
1. **Tailscale** (preferred) — zero-config mesh VPN
2. **WireGuard** — manual tunnel setup
3. **SSH tunnel** — fallback, Desktop manages tunnels
4. **Direct** — only on private networks

Connection config stored in Desktop settings (encrypted at rest).
Multiple VMs can be registered as clusters in `config/clusters.yaml`.

## PowerShell Integration

Desktop includes:
- Embedded terminal (PowerShell on Windows, bash/zsh on Linux/Mac)
- Command palette with snippet search (Ctrl+K)
- One-click "run in terminal" for any snippet
- PowerShell profile helpers for RepoOps CLI shortcuts
