---
title: "Agent Integration & Memory"
status: done
---

# Specification: Agent Integration & Memory

## Overview

`internal/skills` owns the embedded skill templates, harness discovery conventions, rendering, hashing, and plugin package generation.
`plugins/agentsview-memory` is the generated Claude/Codex package built from those templates.
`cmd/agentsview/agent_setup.go`, `skills.go`, `memory.go`, `doctor_memory.go`, and `git_trailer.go` expose the CLI, while `internal/gittrailer` owns hook installation and trailer stamping.

## Architecture

```
internal/skills (templates + hash + plugin renderer)
        │
        ├──► agentsview skills install/list ──► ~/.claude/skills, ~/.agents/skills
        ├──► agentsview agent setup ──► skill + SessionStart hook + MCP memory profile
        └──► go generate ./internal/skills/cmd/render-memory-plugin ──► plugins/agentsview-memory
                                                                          │
                                    Claude /plugin, Codex agent setup ◄───┘
        │
        ├──► agentsview memory session-start ──► local daemon / PostgreSQL target / read target
        └──► agentsview doctor memory ──► readiness report

git commit ──► prepare-commit-msg ──► commit-msg ──► internal/gittrailer ──► Agent-Session trailer
```

## Data Models

### Skill package

| Field | Type | Description |
|---|---|---|
| Harness | string | `claude` or `agents` discovery convention |
| Path | string | Installed skill file path |
| Hash | string | SHA-256 of rendered content |
| Version | string | Template or plugin version used to detect staleness |

### Setup result

| Field | Type | Description |
|---|---|---|
| Client | string | Detected Claude or Codex client |
| Skill | status | Installed, current, stale, or conflict |
| Hook | status | Installed, current, or skipped |
| MCP | status | Installed, current, conflict, or skipped |

### Session trailer

`Agent-Session: <agent>:<session-id>` appended to the commit message by the hook pair.

## API Contracts

CLI only; no dedicated HTTP routes.

| Command | Purpose |
|---|---|
| `agentsview agent setup [--agent claude|codex] [--check] [--force] [--mcp=false] [--print] [--format json]` | Install skill, hook, and MCP profile |
| `agentsview skills install` / `skills list` | Render or inspect skill packages |
| `agentsview memory session-start [--mode ...] [--hook] [--plugin-root ...]` | Run the bounded memory lifecycle action |
| `agentsview doctor memory [--server ...] [--pg] [--plugin-root ...] [--format json]` | Report memory readiness |
| `agentsview git-hook install` | Install the trailer hook pair |

The memory MCP profile is registered as `agentsview mcp --profile memory`.

## Sequences

### Agent setup

1. Setup detects installed clients and their discovery paths.
2. It renders the skill for the client's harness and compares it with any existing file.
3. It installs or updates the SessionStart hook.
4. It inspects the `agentsview` MCP entry, refusing to replace a different command without `--force`.
5. It reports per-client status and changes nothing under `--check`.

### Memory session start

1. The hook or user invokes `memory session-start` with a mode.
2. `local` ensures a writable daemon and requests a coalesced reconciliation.
3. `hosted-contributor` notifies the running PostgreSQL push watcher without starting another writer.
4. `hosted-reader` probes the configured authenticated read target.
5. `--hook` skips the request when no server is running and still records the launcher link.

### Commit trailer

1. `prepare-commit-msg` records the message Git prepared.
2. `commit-msg` detects an unedited message from an agent session.
3. The hook appends `Agent-Session: <agent>:<session-id>` and lets Git continue.

## Technical Decisions

- Templates are embedded and rendered by one package so the CLI and the plugin package cannot diverge.
- Skill packages are identified by content hash and template version, which makes staleness checks cheap and deterministic.
- The hook writes a trailer rather than editing commit content, so editor-authored messages stay under user control.
- Memory lifecycle work is delegated to the daemon or an existing writer instead of spawning a second writer.

## Risks and Unknowns

- Harness conventions may change, invalidating discovery paths and hook formats.
- Parent-run linking depends on agent output formats that can change between versions.
- A stale plugin package can ship an outdated skill if generation is skipped.

## Out of Scope

- Installing coding agents themselves.
- Managing agent credentials or model access.
- Supporting harnesses without a skill or hook convention.
