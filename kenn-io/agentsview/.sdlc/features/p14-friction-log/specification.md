---
title: "Friction Log"
status: done
---

# Specification: Friction Log

## Overview

The Friction Log reads already-stored sessions and turns them into evidence about where agent work went wrong.
`internal/friction` holds heuristic detectors, digest and pattern builders, Markdown and JSON renderers, and a review scheduler.
`internal/kata` is an optional client for an external Kata issue tracker.
`cmd/agentsview/friction.go` and `cmd/agentsview/diagnostics.go` expose the CLI, and `internal/server/huma_routes_friction*.go` exposes the HTTP API and Quality-page reads.

## Architecture

```
Stored sessions (SQLite)
        │
        ▼
internal/friction detectors ──► findings ──► digests ──► recurring patterns
        │                                              │
        ├──► Quality page (frontend + /api/v1/friction/*)
        ├──► agentsview friction run|digest|findings|patterns
        └──► filing (internal/friction/filing) ──► internal/kata client ──► Kata issue
```

Detectors are pure functions over a projected session input (messages, tool calls, timing) and make no model calls.
Digest and pattern builders group findings by time window.
The filing package owns eligibility, duplicate and recurrence checks, reconciliation, and the stored pattern-to-issue link.
Out-of-session failures enter through diagnostic events instead of a session.

## Data Models

### Friction finding

| Field | Type | Description |
|---|---|---|
| ID | string | Stable finding identifier |
| Kind | string | One of corrections, errors, workarounds, deferrals, frustration, interruptions |
| SessionID | string | Source session |
| Message refs | []int | Messages that produced the finding |
| Severity | string | Ranked severity used by pattern ordering |

### Friction digest

| Field | Type | Description |
|---|---|---|
| ID | string | Digest identifier |
| Window start/end | timestamps | Covered time window |
| Findings | []Friction finding | Findings inside the window |

### Friction pattern

| Field | Type | Description |
|---|---|---|
| ID | string | Stable pattern hash |
| Kind | string | Friction kind |
| Count | int | Occurrences across sessions |
| Sessions | []string | Sessions that contributed |

### Kata link

| Field | Type | Description |
|---|---|---|
| PatternID | string | Local pattern |
| Issue | string | Kata issue URL or identifier |
| State | string | Last reconciled issue state |

SQLite tables: `friction_digests`, `friction_digest_sessions`, `friction_findings`, `friction_patterns`, `friction_filing_state`, `friction_issue_links`, `diagnostic_events`.

## API Contracts

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/v1/friction/digests` | List stored digests |
| GET | `/api/v1/friction/digests/{id}` | Read one digest |
| GET | `/api/v1/friction/findings` | List findings |
| GET | `/api/v1/friction/patterns` | List recurring patterns |
| POST | `/api/v1/friction/run` | Build missing digests for a window |
| GET | `/api/v1/friction/diagnostics` | List out-of-session diagnostic events |
| POST/PUT/DELETE | `/api/v1/friction/patterns/{id}/issue` | File, link, or unlink a Kata issue |
| GET | `/api/v1/kata/status` | Report Kata configuration and reachability |

CLI: `agentsview friction run`, `digest`, `findings`, `patterns`, `file`, `link`, `unlink`; `agentsview diagnostics append`; `agentsview kata status`.

## Sequences

### Build a digest

1. `friction run` resolves the requested window (missing digests or one `--date`).
2. Sessions in the window are projected into detector input.
3. Each detector emits findings with message references.
4. Findings are persisted and grouped into a digest.
5. Recurring patterns are recomputed from stored findings.

### File a pattern as a Kata issue

1. The user selects a pattern and requests filing.
2. Eligibility and recurrence checks run, and an existing link short-circuits.
3. The Kata client creates an issue with the rendered pattern body.
4. The issue link and filing state are stored locally; Kata remains the issue source of truth.

## Technical Decisions

- Detection is heuristic and local, so the Friction Log works without a model and without sending content anywhere.
- Kata is disabled by default and gated by `[kata]` config; failures never block detection.
- Filed issue state is reconciled from Kata but never copied into a local issue lifecycle.

## Risks and Unknowns

- Detector precision varies by agent transcript style; patterns can amplify noisy signals.
- Pattern ranking weights are heuristic and may need tuning as new detectors land.

## Out of Scope

- Editing or closing Kata issues from AgentsView.
- Model-based classification of friction events.
