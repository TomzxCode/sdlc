# Architecture

## System overview

```
+-------------------+      +---------------------+      +-------------------+
| Agent Session     | ---> | Sync Engine         | ---> | SQLite Database   |
| Files (disk, S3,  |      | (discovery, parse,  |      | (primary archive) |
| remote, raw sync) |      |  sanitize, write)   |      | + FTS5 indexes    |
+-------------------+      +---------------------+      | + RRF hybrid rank |
                                                       +--------+----------+
                                                                |
                                                                v
+-------------------+      +---------------------+      +-------------------+
| Svelte 5 SPA      | <--- | HTTP Server (Huma)  | <--- | Service Layer     |
| (embedded binary) |      | REST API + SSE      |      | (Direct + HTTP    |
|                   |      | + bearer auth       |      |  backends)        |
+-------------------+      +---------------------+      +--------+----------+
                                                                |
                              +---------------------------------+-----------------+
                              |                                 |                 |
                              v                                 v                 v
                      +------------------+              +------------------+  +------------------+
                      | PostgreSQL Store |              | ClickHouse Store |  | Vector DB        |
                      | (push + read)    |              | (read-only push, |  | (semantic index, |
                      |                  |              |  remote mirror)  |  |  embeddings)     |
                      +------------------+              +------------------+  +------------------+

  Side channels: hosted raw sync (laptop outbox -> operator server -> PostgreSQL
  projection), Kata issue filing from Friction Log patterns, artifact folder sync,
  and single-session push between authenticated instances.
```

## Key components

| Component | Responsibility | Technology |
|---|---|---|
| CLI (cmd/agentsview) | Entry point, cobra commands, daemon lifecycle | Go, cobra, pflag |
| Sync Engine (internal/sync) | Session file discovery, parsing, sanitization, DB writes | Go, fsnotify |
| Session Watcher (internal/sessionwatch) | Polls one session DB state and source file for live refresh | Go, polling |
| Background Poller (internal/poller) | Runs interval-driven background jobs | Go |
| Parsers (internal/parser) | Per-agent session file format parsers | Go |
| SQLite DB (internal/db) | Primary archive: sessions, messages, FTS5, analytics, usage, friction, commits | SQLite, FTS5 |
| Hybrid Search (internal/db RRFMerge) | Fuses FTS5 and vector legs with reciprocal-rank fusion | Go |
| HTTP Server (internal/server) | REST API (Huma), SPA serving, SSE events, bearer auth, CORS | Go, Huma v2 |
| Service Layer (internal/service, internal/servicehttp) | Session service interface with DirectBackend and HTTPBackend | Go |
| Frontend (frontend/) | SPA with session browser, analytics, quality, usage, search, settings UI | Svelte 5, TypeScript, Vite |
| PostgreSQL (internal/postgres) | Push sync from SQLite, read-only serve | Go, pgx |
| ClickHouse (internal/clickhouse) | Push sync from SQLite, remote read-only mirror and serve | Go, ClickHouse driver |
| Vector (internal/vector) | Semantic search index, embeddings encoder and manager | Go, sqlite-vec |
| Raw Ingest (internal/rawcapture, internal/rawcheckpoint, internal/rawsync, internal/rawupload, internal/rawclient, internal/rawderive, internal/rawwatch, internal/rawpath, internal/rawarchive, internal/rawtest) | Authenticated raw custody transport from laptop outbox to derived sessions | Go, device tokens |
| Remote Sync (internal/remotesync) | Archive mirror and delta import over SSH and HTTP | Go, SSH, HTTP |
| Remote Sources (internal/remotesource, internal/archivesource) | Resolve and materialize configured filesystem and remote session sources | Go |
| Session Push (internal/archivepush, internal/requestsign) | Push one archived session to another authenticated instance | Go, signed requests |
| S3 Ingest (internal/ingest, internal/capture, internal/parser S3Discovery) | Opt-in session discovery from S3-compatible roots | Go, AWS SDK S3 |
| MCP Server (internal/mcp) | Exposes archive tools over stdio and HTTP transports | Go, MCP |
| Activity (internal/activity) | Activity aggregation engine and report artifacts | Go |
| Insight (internal/insight) | AI-generated canned and generated session insights | Go |
| Signals (internal/signals) | Session health, outcome, and context heuristics | Go |
| Friction (internal/friction, internal/kata) | Detect friction patterns, build digests, and file them as Kata issues | Go, Kata client |
| Recall (internal/recall) | Recall entry extraction, ranking, and query context | Go |
| Memory and guides (plugins/agentsview-memory, internal/skills) | Conversation-memory plugin, session-start hook, and installable recall skill packages for coding agents | Go, MCP |
| Integration setup (internal/integrations) | Setup flows for external agent and doc integrations | Go |
| Codex cloud (internal/codexcloud) | Imports hosted Codex app-server threads as mirror files | Go |
| Image text (internal/imagetext) | Extracts and indexes text found inside tool-result images | Go |
| Git trailers (internal/gittrailer, internal/worktree) | Links commits to sessions and resolves worktree mappings | Go |
| Session materialize (internal/sessionmaterialize) | Restores a session's original files into a local checkout | Go |
| T3 Code (internal/t3code) | Maps T3 Code threads to agent sessions by reading its live database | Go, SQLite |
| xAI usage (internal/xaiusage) | Polls xAI usage endpoints for usage reporting | Go |
| Artifacts (internal/artifact) | Canonical artifact export, import, store, and folder transport | Go |
| Config (internal/config) | TOML-based config, env vars, CLI flags | Go, BurntSushi/toml |
| Telemetry (internal/telemetry) | Anonymous PostHog reporter with env opt-out | Go, PostHog |
| Shared reads (internal/readbase, internal/storage) | Shared replica and mirror catalog reads | Go |
| Secrets (internal/secrets) | Secret scanning with redacted findings | Go |

## Data flow

1. Agent sessions are written to disk by AI coding agents (Claude, Codex, Cursor, and others), discovered from local folders, filesystem session sources, remote hosts, or opt-in S3 roots.
2. The Sync Engine discovers new or changed session files via file watcher, session watcher, poller, or periodic scan.
3. Each file is dispatched to the appropriate parser based on agent type.
4. Parsed sessions are sanitized and written to SQLite in batches.
5. Raw custody manifests follow a parallel path from laptop outbox through authenticated upload, hosted parsing, and a PostgreSQL projection.
6. The Service Layer exposes sessions through DirectBackend locally or HTTPBackend against a running daemon.
7. The HTTP server serves the REST API from the service layer with bearer auth.
8. The Svelte SPA queries the API and renders session, analytics, quality, and settings views.
9. PostgreSQL and ClickHouse mirrors are populated on-demand via push commands and serve read-only traffic.
10. The Vector index is built on-demand and fused with FTS5 through RRF hybrid search in the database layer.
11. SSE streams on `/api/v1/events` push live updates to connected clients.
12. Remote sync mirrors archives across machines over SSH or HTTP with delta import; single-session push sends one session to another authenticated instance.
13. The MCP server exposes archive search, recall, and conversation-memory tools to external agents.
14. Friction patterns detected from stored sessions are shown in the Quality page and can be filed as Kata issues.
15. Git commit trailers link commits back to the sessions that produced them.

## Infrastructure

| Aspect | Detail |
|---|---|
| CI/CD | GitHub Actions (see .github/workflows/) |
| Build | Makefile-based; CGO_ENABLED=1 + fts5 build tag |
| Desktop | Tauri wrapper for macOS (DMG) and Windows |
| Container | Docker image published to ghcr.io |
| Package | Homebrew cask for desktop app |
| Telemetry | Anonymous PostHog ping (opt-out), disabled in test binaries |
| Release | GitHub Releases with GoReleaser or similar |
| Linting | golangci-lint with NilAway |

## Entity relationship diagram

```mermaid
erDiagram
    sessions ||--o{ messages : contains
    sessions ||--o{ tool_calls : records
    sessions ||--o{ insights : summarizes
    sessions ||--o{ usage_events : meters
    sessions ||--o{ session_project_assignments : assigns
    sessions ||--o{ session_project_identity_snapshots : snapshots
    sessions ||--o{ recall_entries : recalls
    sessions ||--o{ usage_facts : rolls_up
    sessions ||--o{ commit_links : links
    sessions ||--o{ session_labels : labels
    sessions ||--o{ friction_digest_sessions : summarized_in
    projects ||--o{ session_project_assignments : groups
    projects ||--o{ project_identity_observations : observes
    projects ||--o{ worktree_project_mappings : maps
    messages ||--o{ tool_calls : invokes
    usage_events ||--o{ usage_facts : aggregates
    cursor_usage_events ||--o{ cursor_usage_facts : aggregates
    model_pricing ||--o{ usage_events : prices
    genai_pricing ||--o{ usage_events : prices
    friction_digests ||--o{ friction_digest_sessions : covers
    friction_digests ||--o{ friction_findings : contains
    friction_findings ||--o{ friction_issue_links : files
    commit_links ||--o{ commit_trailers : carries
    sessions {
        string id PK
        string project
        string agent
        int started_at
        int updated_at
    }
    messages {
        string session_id FK
        int idx
        string role
        string content
    }
    tool_calls {
        string session_id FK
        string tool_name
        string payload
    }
    insights {
        string session_id FK
        string summary
    }
    usage_events {
        string session_id FK
        string model
        int tokens
    }
    projects {
        string name PK
    }
    recall_entries {
        string session_id FK
        string content
    }
    friction_digests {
        string id PK
        string window_start
        string window_end
    }
    friction_findings {
        string id PK
        string digest_id FK
        string pattern_type
        string severity
    }
    friction_issue_links {
        string finding_id FK
        string issue_url
    }
    commit_links {
        string session_id FK
        string commit_sha
    }
```
