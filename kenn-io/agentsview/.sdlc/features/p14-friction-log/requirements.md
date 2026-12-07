---
title: "Friction Log"
status: done
---

# Requirements: Friction Log

## Overview

The Friction Log turns recorded sessions into evidence about where agent work went wrong.
Heuristic detectors read stored messages and tool calls to find corrections, errors, workarounds, deferrals, frustration, and interruptions.
Findings are grouped into time-windowed digests and recurring patterns, shown on the Quality page and through the `agentsview friction` CLI, and can be filed as issues in an external Kata tracker.

## Stakeholders

| Stakeholder | Interest |
|---|---|
| Developer | Sees recurring friction without rereading transcripts, and files patterns as issues |
| Operator | Controls whether friction detection and Kata filing are enabled |
| Agent | Records out-of-session failures through `agentsview diagnostics append` |

## Functional Requirements

| ID | Priority | Requirement |
|---|---|---|
| FR-1 | Must | The system shall detect friction events from stored sessions using heuristic detectors (corrections, errors, workarounds, deferrals, frustration, interruptions) |
| FR-2 | Must | The system shall group findings into time-windowed digests and recurring patterns without calling a model |
| FR-3 | Must | The system shall expose digests, findings, and patterns through the Quality page and the `agentsview friction` CLI |
| FR-4 | Must | The system shall expose friction data through `/api/v1/friction/*` read endpoints |
| FR-5 | Must | The system shall let a user file a pattern as a Kata issue and keep only the pattern-to-issue link locally |
| FR-6 | Must | The system shall keep Kata disabled by default and require explicit `[kata]` configuration |
| FR-7 | Must | The system shall link findings to their source session and messages |
| FR-8 | Should | The system shall let users turn the Friction Log on from its empty state |
| FR-9 | Should | The system shall accept out-of-session diagnostic events for the Friction Log through `agentsview diagnostics append` |
| FR-10 | Should | The system shall reconcile filed issue state without making Kata the local source of truth |

## Non-Functional Requirements

| ID | Priority | Category | Requirement |
|---|---|---|---|
| NFR-1 | Must | Performance | Digest generation and pattern ranking stay local and bounded by the requested window |
| NFR-2 | Must | Reliability | A failed Kata request must not block or fail friction detection |
| NFR-3 | Must | Privacy | No session content leaves the machine unless the user enables Kata filing |

## Acceptance Criteria

- [ ] **FR-1**
    - **Given** a session containing a user correction of the agent
    - **When** friction detection runs
    - **Then** a correction finding is recorded for that session
- [ ] **FR-3**
    - **Given** a digest window with findings
    - **When** the user opens the Quality page
    - **Then** the digest and its patterns are shown
- [ ] **FR-5**
    - **Given** Kata is configured and a pattern exists
    - **When** the user files the pattern
    - **Then** a Kata issue is created and the link is stored locally
- [ ] **FR-6**
    - **Given** no `[kata]` section
    - **When** the user opens Kata status
    - **Then** the integration reports disabled

## Open Questions

1. Which detectors should carry the most weight when ranking recurring patterns?
