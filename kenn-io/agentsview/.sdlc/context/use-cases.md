# Use Cases

## Supported

| ID | Use case | Actor | Description |
|---|---|---|---|
| UC-1 | Understand what happened across past agent sessions | Developer | The developer syncs on-disk session folders from the supported agents into a local SQLite archive and browses sessions, messages, and tool calls in one place. |
| UC-2 | Find a past conversation by its text | Developer | The developer searches all message content with FTS5, narrowing results by project, date, and CJK-aware phrase matching. |
| UC-3 | Find a past conversation by meaning | Developer | The developer searches past sessions through an embeddings index, optionally combined with full-text ranking. |
| UC-4 | Understand token spend | Developer | The developer reviews daily, per-model, and per-session token consumption and cost estimates computed from automatic pricing data. |
| UC-5 | Assess how the team uses agents | Engineering manager | The engineering manager inspects activity heatmaps, tool usage, velocity metrics, and project breakdowns in the web UI and stats CLI. |
| UC-6 | See session health and outcomes | Developer | The developer reads health grades, outcome classifications, and tool-failure signals from stored transcripts to spot stalled or failing work. |
| UC-7 | Find recurring friction in agent work | Developer | The developer reviews the Quality page and Friction Log for corrections, workarounds, deferrals, frustration, and interruptions, then files patterns as Kata issues. |
| UC-8 | Share a session archive with a team | Engineering manager | The engineering manager pushes the local archive to a shared PostgreSQL instance and serves read-only team dashboards from it. |
| UC-9 | Mirror the archive to ClickHouse | Operator | The operator pushes session data to ClickHouse and serves the web UI read-only from that remote backend. |
| UC-10 | Browse sessions with live updates | Developer | The developer navigates the Svelte SPA with keyboard-first controls and watches active sessions update live over SSE. |
| UC-11 | Read session data programmatically | Developer | The developer reads sessions, search results, usage, commits, and analytics through the OpenAPI 3.1 REST endpoints. |
| UC-12 | Give an AI agent access to past context | AI agent via MCP | The agent queries past sessions, recall entries, conversation memory, and bundled guides through the read-only MCP server over stdio or StreamableHTTP. |
| UC-13 | Build and consult durable knowledge from sessions | Developer | The developer extracts, approves, and queries distilled recall entries and conversation memory that link back to their supporting transcript evidence. |
| UC-14 | Take session data out of the tool | Developer | The developer exports sessions as HTML, JSON, NDJSON, insight or friction markdown, streams raw source JSONL, publishes to GitHub Gist, and builds hour/day/digest/range reports. |
| UC-15 | Check the archive for leaked secrets | Operator | The operator runs secret scans over session content and reviews the redacted findings list. |
| UC-16 | Generate summaries of recorded work | Developer | The developer generates and reviews AI-produced Activity Insights derived from recorded session data. |
| UC-17 | Use the same archive in a desktop app | Developer | The developer runs the macOS or Windows Tauri desktop wrapper, which shares the same local daemon, archive, and web UI. |
| UC-18 | Bring sessions from other machines into one archive | Operator | The operator pulls session data from remote machines via HTTP remote sync, filesystem session sources, artifact folder sync, opt-in S3 roots, or hosted raw sync, and can push one archived session to another authenticated instance. |
| UC-19 | Record one-shot CI agent runs | Developer | The developer records a single non-interactive agent execution in CI with its streams, exit outcome, and versioned usage result. |
| UC-20 | Resume or reproduce a past session | Developer | The developer resumes a session in its original local checkout by materializing its files, or reopens it in a Rex pane on macOS. |
| UC-21 | Search text that appears only in images | Developer | The developer searches text captured inside tool-result images, backed by the local image-text index. |
| UC-22 | Operate the server and archive | Operator | The operator manages the daemon lifecycle, runs doctor diagnostics, and maintains the archive with compact, migrate, prune, image-storage, and machine-adoption commands. |

## Wanted

| ID | Use case | Actor | Description | Signal |
|---|---|---|---|---|
| — | No wanted use cases identified | — | No not-yet-built goal with roadmap, issue, or TODO evidence was found during this pass. | None |

## Out of scope

- Cloud-hosted version or SaaS offering.
- Multi-user access control beyond the optional bearer token.
- Replacing the AI coding agents themselves.
- Editing or modifying sessions (the viewer is read-only apart from soft-delete).
- Real-time collaboration features.
- A portable DuckDB mirror (removed in favor of PostgreSQL and ClickHouse mirrors).
