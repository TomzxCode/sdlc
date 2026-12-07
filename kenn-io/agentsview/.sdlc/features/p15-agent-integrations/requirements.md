---
title: "Agent Integration & Memory"
status: done
---

# Requirements: Agent Integration & Memory

## Overview

This feature installs AgentsView into coding agents so an agent can search the user's past session history before it starts work.
It renders and installs conversation-history skill packages, registers a focused memory MCP profile, installs a fail-open SessionStart hook, ships a conversation-memory plugin for Claude Code and Codex, runs the bounded memory lifecycle action those packages call, reports memory readiness, and stamps commits with the agent session that produced them.
The user-facing entry points are `agentsview agent setup`, `agentsview skills`, `agentsview memory session-start`, `agentsview doctor memory`, and `agentsview git-hook`.

## Stakeholders

| Stakeholder | Interest |
|---|---|
| Developer | Installs archive search into Claude Code or Codex in one command and can check what is installed |
| Agent | Receives prior-session context through a skill, the memory MCP profile, and the SessionStart hook |
| Operator | Keeps setup idempotent, inspectable, and recoverable without clobbering existing configuration |

## Functional Requirements

| ID | Priority | Requirement |
|---|---|---|
| FR-1 | Must | `agentsview agent setup` shall detect installed Claude Code and Codex clients and install the skill, SessionStart hook, and focused MCP profile for each |
| FR-2 | Must | Setup shall refuse to replace a different `agentsview` MCP entry unless `--force` is passed, and shall leave unrelated entries intact |
| FR-3 | Must | Setup shall support `--check` (no changes), `--print` (print MCP commands), `--mcp=false` (skill only), and `--format json` |
| FR-4 | Must | `agentsview skills install|list` shall render harness-specific skill packages into each harness discovery path and report hash and staleness state |
| FR-5 | Must | `agentsview memory session-start` shall run a bounded lifecycle action in `local`, `hosted-contributor`, and `hosted-reader` modes |
| FR-6 | Must | `memory session-start --hook` shall skip the refresh request when no server is running while still recording the launcher link |
| FR-7 | Must | `agentsview doctor memory` shall report the selected target identity, backend, read-only state, lexical and semantic coverage, source telemetry, and server version |
| FR-8 | Must | The conversation-memory plugin package shall ship Claude and Codex manifests, MCP configuration, a search agent, and a SessionStart hook generated from the same templates |
| FR-9 | Must | `agentsview git-hook install` shall install a `prepare-commit-msg` and `commit-msg` pair that stamps an `Agent-Session: <agent>:<session-id>` trailer |
| FR-10 | Should | The git hook shall leave editor commits, comment-only messages, and `git revert --no-edit` or rebase picks unchanged |
| FR-11 | Should | Without the hook, sync shall link an agent run to the shell call that launched it when the run prints a usable session id |

## Non-Functional Requirements

| ID | Priority | Category | Requirement |
|---|---|---|---|
| NFR-1 | Must | Reliability | The SessionStart hook fails open and never blocks the agent when AgentsView is unavailable |
| NFR-2 | Must | Safety | Setup never overwrites edited skill files or an unrelated MCP entry without `--force` |
| NFR-3 | Must | Idempotence | Re-running setup, skills install, or git-hook install leaves an already-correct installation unchanged |
| NFR-4 | Must | Privacy | Memory lifecycle actions target the user's configured archive and never upload session content by default |

## Constraints

- Skill and plugin contents are embedded in the binary and versioned with `MemoryPluginVersion`.
- Plugin manifests and the generated package must be regenerated when templates change.
- macOS parent-run linking is unverified; Linux and Windows are the supported hook paths.

## Acceptance Criteria

- [ ] **FR-1**
    - **Given** Claude Code is installed and no AgentsView skill exists
    - **When** `agentsview agent setup` runs
    - **Then** the skill, SessionStart hook, and memory MCP profile are installed for that client
- [ ] **FR-2**
    - **Given** an MCP entry named `agentsview` points at a different command
    - **When** setup runs without `--force`
    - **Then** setup reports the conflict and changes nothing
- [ ] **FR-3**
    - **Given** a configured client
    - **When** `agentsview agent setup --check` runs
    - **Then** no files are written and readiness is reported
- [ ] **FR-4**
    - **Given** a harness discovery path
    - **When** `agentsview skills list` runs after install
    - **Then** the package is reported as current, and as stale after a template version bump
- [ ] **FR-5**
    - **Given** a running local daemon
    - **When** `agentsview memory session-start` runs in local mode
    - **Then** the daemon performs a coalesced background reconciliation
- [ ] **FR-7**
    - **Given** a reachable archive
    - **When** `agentsview doctor memory` runs
    - **Then** target identity, backend, read-only state, and coverage are printed
- [ ] **FR-9**
    - **Given** an installed git hook and an agent session env
    - **When** the user commits with `-m`
    - **Then** the commit carries an `Agent-Session` trailer

## Conflicts

None identified.

## Open Questions

1. Which additional harnesses should get a first-class skill discovery convention?
2. How should parent-run linking be verified on macOS?
