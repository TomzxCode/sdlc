---
title: "Web & Desktop Apps"
status: done
---

# Test Plan: Web & Desktop Apps

## Scope

Native desktop app (`packages/desktop`), web entry (`packages/desktop/apps/web`), and shared UI components (`packages/ui`) as present in this checkout.

## Unit Tests

| ID | Description | Input | Expected Output |
|---|---|---|---|
| TC-1 | UI package component tests (when present) | Component props/state | Expected render/behavior |
| TC-2 | Desktop workspace guardrails | `packages/desktop` scripts | Checks pass |
| TC-3 | Desktop build smoke | Desktop/web build commands | Build succeeds |

## Integration Tests

| ID | Description | Preconditions | Expected Outcome |
|---|---|---|---|
| TC-4 | Desktop connects to server | Server running | Session data loads and actions work |
| TC-5 | Web entry connects to server | Server running and web build served | Session data loads and actions work |

## End-to-End Tests

| ID | Description | Steps | Expected Outcome |
|---|---|---|---|
| TC-6 | Core session flow in desktop app | Launch app, open session, send prompt | Prompt/response flow works |

## Coverage Matrix

| Requirement | Test Cases |
|---|---|
| FR-01 | TC-4, TC-5, TC-6 |
| FR-02 | TC-3, TC-6 |
| FR-03 | TC-3 |
| FR-04 | TC-2 |
| FR-05 | TC-6 |

## Test Files

- `packages/ui/` package tests (when present in checkout)
- `packages/desktop/scripts/guardrails.*` and desktop build scripts (workspace verification; no automated test suite by policy)
