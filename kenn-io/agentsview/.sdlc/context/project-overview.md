# Project overview

## Purpose

agentsview is a local-first viewer for AI agent sessions.
It syncs session data from disk into SQLite with FTS5 full-text search.
It serves a Svelte 5 SPA via an embedded Go HTTP server.
It provides real-time updates via SSE.
The goal is to let developers browse, search, and track costs across all their AI coding agents in one place.
Everything stays local with no accounts by default, and sharing features are opt-in.

## Key stakeholders

| Stakeholder | Role | Interest |
|---|---|---|
| Individual developers | End users | Browse and search past AI sessions, track token usage and costs, analyze productivity |
| Engineering managers | Evaluators | Team-wide visibility via PostgreSQL sync, analytics dashboards |
| AI agent users | End users | Review session history, find past solutions, export conversations |
| Open source contributors | Contributors | Extend parser support for new agents, fix bugs, improve performance |
| thekenn (kenn-io) | Maintainer | Project direction, architecture decisions, release management |

## Scope

**In scope:**
- Session discovery, parsing, and indexing from 85 agent types (75 documented in the README) across local folders, filesystem session sources, and opt-in S3 roots
- Full-text search (FTS5) across all message content
- Semantic search (opt-in) via OpenAI-compatible or local embeddings
- Token usage and cost tracking with automatic pricing
- Analytics dashboard with activity heatmaps, tool usage, velocity metrics
- Session intelligence: health grades, outcome classification, and tool-failure signals
- Quality page and Friction Log with pattern detection, plus optional filing of friction patterns as Kata issues
- PostgreSQL sync for team/shared access
- ClickHouse push and read-only serve as a remote mirror backend
- REST API with OpenAPI 3.1 schema
- Svelte 5 SPA frontend embedded in the Go binary
- Live updates via SSE as active sessions receive new messages
- Recall corpus of distilled knowledge with transcript evidence, CLI, MCP query_recall, and corpus browser
- Conversation memory and bundled conversation-history guides exposed to agents through MCP and the plugin
- Export via insight HTML, friction markdown, GitHub Gist publishing, session JSON/NDJSON, raw source JSONL streaming, and report hour/day/digest/range artifacts
- Secret scanning across session content
- AI-generated Activity Insights from session data
- MCP (Model Context Protocol) server for AI tool integration (stdio and StreamableHTTP, read-only)
- Remote sync from other machines via HTTP (preferred) and SSH (deprecated, critical fixes only), plus pushing one archived session to another instance
- S3-compatible object storage for session discovery (opt-in s3:// roots, dedicated handling for Claude, Codex, and Cursor)
- Artifact folder sync between machines through a trusted shared folder
- Agent resume integration (local checkouts via session materialize, Rex panes on macOS)

**Out of scope:**
- Cloud-hosted version or SaaS offering
- Multi-user access control (no user accounts; optional auth via bearer token)
- Replacing the AI coding agents themselves
- Editing or modifying sessions (read-only viewer with soft-delete)
- Real-time collaboration features

## Key constraints

- CGO_ENABLED=1 and the fts5 build tag are required for the SQLite driver and FTS5 support
- Must bind to localhost by default for security (DNS rebinding protection)
- Session data must remain local by default; PostgreSQL, ClickHouse, S3 ingest, Gist publishing, and hosted raw sync are opt-in
- Must support offline operation with no external dependencies
- SQLite is the primary archive; PostgreSQL and ClickHouse are secondary mirrors
- Desktop app targets macOS and Windows via a Tauri wrapper
- Must parse diverse session file formats from the supported agents with varying structures
