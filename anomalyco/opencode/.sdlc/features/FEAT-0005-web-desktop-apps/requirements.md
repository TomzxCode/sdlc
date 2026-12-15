---
title: "Web & Desktop Apps"
status: done
---

# Requirements: Web & Desktop Apps

## Overview

OpenCode ships a native desktop application and a browser/web entry built from the Rust/Rune workspace in `packages/desktop`.
The desktop app provides a graphical session experience on macOS, Windows, and Linux.
The web entry shares the same desktop codebase through `packages/desktop/apps/web`.
Shared web UI primitives also exist in `packages/ui`.

## Stakeholders

| Stakeholder | Interest |
|---|---|
| End users | A polished graphical experience without a terminal |
| Desktop users | Native installers and background updates on supported platforms |
| Core team | Shared runtime and UI crates across desktop and web entry points |

## Functional Requirements

Order rows by priority: Must first, then Should, then May.

| ID | Priority | Requirement |
|---|---|---|
| FR-01 | Must | The desktop app shall connect to an OpenCode server and render sessions, messages, and tool activity. |
| FR-02 | Must | The desktop app shall run as a native Rune application on macOS, Windows, and Linux. |
| FR-03 | Must | The project shall produce distributable desktop builds for supported platforms. |
| FR-04 | Should | The desktop and web entries shall share code through the `packages/desktop` workspace crates and apps. |
| FR-05 | Should | The desktop app shall support platform-native capabilities such as file pickers, external open, and updates where configured. |

## Non-Functional Requirements

Order rows by priority: Must first, then Should, then May.

| ID | Priority | Category | Requirement |
|---|---|---|---|
| NFR-01 | Must | Usability | The graphical experience shall support core session flows available to users. |
| NFR-02 | Should | Performance | The native UI shall remain responsive during session rendering and local interactions. |

## Constraints

- UI/core product features require design review with the core team before implementation.
- Desktop and web app commands run from `packages/desktop` (see `packages/desktop/AGENTS.md`).
- `packages/desktop` has no automated tests by workspace policy; verification relies on build/run checks and guardrails.

## Acceptance Criteria

Every FR and NFR shall have at least one acceptance criterion.

Order criteria by FRs first (sorted by ID), then NFRs (sorted by ID).

- [ ] **FR-01**
    - **Given** a server is running
    - **When** the desktop or web app connects
    - **Then** sessions render and new prompts can be submitted
- [ ] **FR-02**
    - **Given** a supported desktop platform
    - **When** the app launches
    - **Then** the native Rune UI starts and can load a session workspace
- [ ] **FR-03**
    - **Given** a release build
    - **When** packaging runs
    - **Then** platform-specific desktop artifacts are produced per the desktop release workflow

## Conflicts

None identified yet.

## Open Questions

1. Which desktop capabilities are exposed in the browser/web entry versus native-only builds?
