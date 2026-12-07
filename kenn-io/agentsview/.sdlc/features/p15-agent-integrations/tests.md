---
title: "Agent Integration & Memory"
status: done
---

# Test Plan: Agent Integration & Memory

## Scope

Skill rendering and staleness, plugin package generation, agent setup flows, memory lifecycle modes, memory readiness reporting, and git hook trailer stamping.
Tests use temporary home and repository directories and never touch a real user installation.

## Unit Tests

| Test file | Covers |
|---|---|
| `internal/skills/skills_test.go` | Harness rendering, hashing, staleness |
| `internal/skills/plugin_package_test.go` | Generated plugin package matches templates |
| `internal/gittrailer/session_test.go` | Session detection and trailer formatting |
| `cmd/agentsview/memory_parent_test.go` | Parent-run linking |
| `cmd/agentsview/memory_parent_windows_test.go` | Windows parent-run linking |

## Integration Tests

| Test file | Covers |
|---|---|
| `cmd/agentsview/agent_setup_test.go` | Setup, conflict, `--check`, `--print`, `--force`, `--mcp=false` |
| `cmd/agentsview/skills_test.go` | `skills install` and `skills list` |
| `cmd/agentsview/memory_test.go` | `memory session-start` modes and `--hook` |
| `cmd/agentsview/doctor_memory_test.go` | Readiness report fields and error cases |
| `cmd/agentsview/git_trailer_test.go` | Hook content, install, and stamping edge cases |

## End-to-End Tests

Setup against a real Claude Code or Codex installation is not automated; the plugin and hook behavior is covered by the CLI tests above.

## Edge Cases and Failure Scenarios

- A different `agentsview` MCP entry exists: setup refuses without `--force`.
- `--check` on a stale install: reports stale and writes nothing.
- `--hook` with no running server: returns quickly and records the launcher link.
- Comment-only or blank commit message: the hook leaves it unchanged.
- Editor commit that keeps the template: the hook adds no trailer.
- Cherry-pick or amend from another session: behavior matches the documented cases.

## Test Infrastructure

`cmd/agentsview/memory_parent_test.go` uses fixture process trees.
`internal/skills/plugin_package_test.go` regenerates the package in memory and compares it with `plugins/agentsview-memory`.

## Coverage Matrix

| Requirement | Tests |
|---|---|
| FR-1, FR-2, FR-3 | `agent_setup_test.go` |
| FR-4 | `skills_test.go`, `skills_test.go` (internal) |
| FR-5, FR-6 | `memory_test.go`, `memory_parent_test.go` |
| FR-7 | `doctor_memory_test.go` |
| FR-8 | `plugin_package_test.go` |
| FR-9, FR-10 | `git_trailer_test.go`, `gittrailer/session_test.go` |
| FR-11 | `memory_parent_test.go` |
