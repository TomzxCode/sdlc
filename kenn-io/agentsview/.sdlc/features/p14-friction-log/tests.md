---
title: "Friction Log"
status: done
---

# Test Plan: Friction Log

## Scope

Detection, digest and pattern construction, rendering, Kata filing and reconciliation, diagnostics ingestion, the CLI commands, and the HTTP routes.
Kata network calls are exercised against fakes and recorded fixtures.

## Unit Tests

| Test file | Covers |
|---|---|
| `internal/friction/detect_corrections_test.go` | Correction detection |
| `internal/friction/detect_errors_test.go` | Error detection |
| `internal/friction/detect_text_test.go` | Text-based detectors |
| `internal/friction/frustration_test.go` | Frustration signals |
| `internal/friction/iteration_test.go` | Iteration and retry detection |
| `internal/friction/kinds_test.go` | Finding kinds |
| `internal/friction/patterns_test.go` | Pattern grouping and ranking |
| `internal/friction/noise_test.go` | Noise filtering |
| `internal/friction/format_test.go`, `internal/friction/render_md_test.go` | Markdown and JSON rendering |
| `internal/friction/golden_test.go` | Golden digest output |
| `internal/friction/links_test.go` | Finding-to-message links |
| `internal/friction/input_test.go` | Session projection into detector input |
| `internal/friction/filing/eligible_test.go` | Filing eligibility |
| `internal/friction/filing/filer_test.go` | Issue creation |
| `internal/friction/filing/reconcile_test.go` | Issue state reconciliation |
| `internal/friction/filing/recur_test.go` | Recurrence handling |
| `internal/kata/client_test.go`, `internal/kata/budget_test.go` | Kata client and budget |
| `internal/friction/review/runner_test.go`, `internal/friction/review/snapshot_test.go`, `internal/friction/review/fold_test.go` | Review scheduler and fold logic |

## Integration Tests

| Test file | Covers |
|---|---|
| `cmd/agentsview/friction_test.go` | `friction` command group |
| `cmd/agentsview/friction_issue_test.go` | File, link, unlink commands |
| `cmd/agentsview/friction_review_test.go` | Scheduled review |
| `cmd/agentsview/friction_schedule_test.go` | Cadence and timing |
| `cmd/agentsview/diagnostics_test.go` | `diagnostics append` |
| `cmd/agentsview/kata_test.go` | `kata status` |
| `internal/server/huma_routes_friction_test.go` | Friction read routes |
| `internal/server/huma_routes_friction_issue_test.go` | Pattern issue routes |
| `internal/server/friction_autofile_test.go`, `friction_capability_test.go` | Autofile and capability flags |
| `internal/server/kata_routes_test.go` | Kata status route |

## End-to-End Tests

No dedicated browser test targets the full Quality-to-Kata flow; the CLI and route tests above cover the pipeline.

## Edge Cases and Failure Scenarios

- Kata unreachable or misconfigured: detection and CLI reads still succeed, and filing reports a clear error.
- Duplicate or already-filed pattern: no second issue is created.
- Empty window: digest build produces no findings and no pattern rows.
- Malformed transcript fields are skipped rather than aborting detection.
- Concurrent digest runs do not duplicate stored findings.

## Test Infrastructure

`internal/friction/testdata/` holds recorded transcripts and golden output.
`internal/friction/helpers_test.go` and `internal/kata/conn_test.go` provide shared fixtures.

## Coverage Matrix

| Requirement | Tests |
|---|---|
| FR-1 | `detect_*_test.go`, `kinds_test.go` |
| FR-2 | `patterns_test.go`, `golden_test.go` |
| FR-3 | `cmd/agentsview/friction_test.go`, `huma_routes_friction_test.go` |
| FR-4 | `huma_routes_friction_test.go` |
| FR-5 | `cmd/agentsview/friction_issue_test.go`, `filing/filer_test.go` |
| FR-6 | `cmd/agentsview/kata_test.go`, `kata_routes_test.go` |
| FR-7 | `links_test.go` |
| FR-9 | `diagnostics_test.go` |
| FR-10 | `filing/reconcile_test.go` |
