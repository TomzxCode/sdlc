# Vocabulary

## Domain Terms

| Term | Definition |
|---|---|
| agent | An AI coding tool that produces session files (Claude, Codex, Cursor, etc.) |
| archive push | Sending one archived session to another authenticated AgentsView instance |
| artifact | A normalized, versioned session payload exchanged between machines via artifact folder sync |
| checkpoint | A durable progress marker recording how far a sync, parse, export, or upload job has advanced |
| compaction | An agent-side summarization of conversation context to reclaim window space, tracked as a session health signal |
| conversation memory | Persisted memory entries and working context that an agent reads and writes across sessions |
| conversation-history guide | A bundled workflow document exposed to agents through MCP and the `agentsview skills` command |
| effective classification | A session's project after precedence rules apply, reconstructed from inferred classification, the active mapping rule set, and any session assignment |
| embedding | A vector representation of text used for semantic search |
| friction digest | A time-windowed rollup of detected friction events across sessions |
| friction finding | A detected correction, error, workaround, deferral, frustration, or interruption worth reviewing |
| FTS5 | SQLite Full-Text Search version 5, used for message content search |
| generation | A versioned batch of derived data, either one embedding index built with a specific model and dimensions or one accepted batch of raw-synced source files |
| harness | The runtime that executes an agent and persists its session files, such as DeepSeek Harness |
| image text | Text extracted from tool-result images and indexed for search |
| inferred classification | A session's project derived from session evidence before mapping rules or session assignments apply |
| insight | An AI-generated summary or analysis of session data |
| Kata | External issue tracker that receives Friction Log patterns |
| message | An individual turn in a session (user prompt, assistant response, tool result) |
| observed folder | A working directory recorded by one or more sessions, identified by source archive, machine, and normalized path |
| parse diff | The difference between two parser runs, used to detect incremental changes |
| parser | Code that reads an agent-specific session file format and extracts structured data |
| poller | The interval-driven background scheduler that runs periodic jobs such as sync and maintenance |
| project | A named group of sessions that belong to the same codebase |
| project identity | The git remote and worktree mapping used to disambiguate projects |
| pull quote | A notable excerpt extracted from session messages, used in reports |
| raw capture | Local preservation of original provider session files into a durable upload outbox without parsing their content |
| raw archive | Durable store of original provider session files (raw_archive_* tables, internal/rawarchive) kept alongside derived sessions |
| raw sync | Upload of original session files to an operator-managed server for later hosted processing |
| recall entry | A distilled, reusable fact extracted from session history with evidence links |
| remote sync | Syncing sessions from other machines via SSH or HTTP |
| secret finding | Detected credentials or secrets in session content, stored with redacted matches |
| session | A single conversation or interaction with an AI coding agent, typically one run or launch |
| session assignment | An explicit project assignment that takes precedence over mapping rules and inferred classification |
| session materialize | Restoring a session's original files into a local checkout so the session can be resumed |
| session watch | Live polling of one session's database state and source-file mtime, shared by the SSE handler and the session watch command |
| signal | A health or outcome indicator computed from session content (success/failure, tool health, context pressure) |
| source Agents View | The AgentsView instance that owns an archive's ingestion and project corrections and can publish read-only mirrors |
| sync | The process of discovering new or changed session files and updating the database |
| tool call | An invocation of a tool or function by the AI agent during a session |
| usage event | A record of token consumption during a session or portion of a session |
| worktree | A git working tree (main or linked checkout) used with mapping rules to attribute sessions to projects |
| T3 Code | An agent harness whose local database can be read to link threads to agent sessions |
| xAI usage | Usage data collected from xAI provider endpoints for cost/usage reporting |


## Technical Terms

| Term | Definition |
|---|---|
| AWS SDK S3 | aws-sdk-go-v2 S3 client used for opt-in session discovery from object storage |
| CGO | Go's mechanism for calling C code, required for the sqlite3 driver |
| ClickHouse | Columnar analytics database supported as a remote mirror and read store |
| cobra | CLI framework for Go |
| CockroachDB | PostgreSQL-compatible distributed database supported as a shared-database target |
| CWD | Current Working Directory, used for sync path filtering |
| docbank | kenn-io document integration library used by internal/integrations |
| fsnotify | Go library for filesystem event notification |
| FTS5 | SQLite virtual table module for full-text indexing and search |
| golangci-lint | Go linter aggregator |
| Huma | OpenAPI 3.1 REST framework for Go |
| kit | go.kenn.io/kit shared runtime library (config, telemetry, vector, backends) |
| kit-ui | Shared UI component library (@kenn-io/kit-ui) used in the frontend |
| LiteLLM | Open-source LLM pricing catalog used for cost estimation |
| MCP | Model Context Protocol, a protocol for AI tools to expose capabilities |
| NilAway | Go nil pointer analysis tool |
| orval | TypeScript API client generator driven by the Huma OpenAPI spec |
| Paraglide | i18n framework used in the Svelte frontend for message catalogs |
| pgx | PostgreSQL driver for Go |
| PostgreSQL | Relational database used as a shared sync target and read store |
| PostHog | Analytics platform behind the anonymous telemetry ping |
| RRF | Reciprocal Rank Fusion, a method for merging FTS5 and semantic search results |
| SQLite | Embedded relational database used as the primary session archive |
| sqlite-vec | SQLite extension for vector similarity search |
| SSE | Server-Sent Events, used for real-time UI updates |
| Svelte 5 | Frontend framework using runes for reactivity |
| Tauri | Desktop application framework wrapping web UIs |
| testify | Go testing library with assertions and mocking |
| TOML | Tom's Obvious Minimal Language, used for configuration files |
| zstd | Zstandard compression, used for archived raw frames |

## Acronyms and Abbreviations

| Abbreviation | Expansion |
|---|---|
| ADR | Architecture Decision Record |
| API | Application Programming Interface |
| CGO | C Go interoperability |
| CI/CD | Continuous Integration / Continuous Deployment |
| CLI | Command Line Interface |
| CORS | Cross-Origin Resource Sharing |
| CSP | Content Security Policy |
| CRUD | Create, Read, Update, Delete |
| DDL | Data Definition Language |
| DMG | Apple Disk Image |
| DSN | Data Source Name |
| FTS | Full-Text Search |
| FTS5 | Full-Text Search version 5 |
| IDE | Integrated Development Environment |
| LOTR | LLM Organized Tree of Retrievals (from internal/insight) |
| MCP | Model Context Protocol |
| OCR | Optical Character Recognition (image text extraction) |
| OTel | OpenTelemetry |
| PG | PostgreSQL |
| REST | Representational State Transfer |
| RRF | Reciprocal Rank Fusion |
| S3 | Simple Storage Service (Amazon S3-compatible) |
| SHM | Shared Memory |
| SPA | Single Page Application |
| SSE | Server-Sent Events |
| SSH | Secure Shell |
| TUI | Terminal User Interface |
| WAL | Write-Ahead Logging |
