---
title: "Web & Desktop Apps"
status: done
---

# Specification: Web & Desktop Apps

## Overview

`packages/desktop` is a self-contained Rust/Rune workspace that contains the native desktop app, the browser/web entry, shared crates, and platform packaging scripts.
The desktop binary and web entry share runtime crates.
`packages/ui` remains a shared web component library in the monorepo.

## Architecture

```
Desktop app (packages/desktop/apps/desktop, Rune)
    |
    +-- shared runtime crates (packages/desktop/crates/*)
    |
    +-- web entry (packages/desktop/apps/web, WebGPU/wasm)

Both connect to the OpenCode server API (packages/server)
```

## Data Models

The apps consume server-projected session/message/config shapes.
Local UI state is managed by the desktop workspace; no separate web-app-owned durable schema is defined in this checkout.

## API Contracts

The apps consume the HTTP API (see FEAT-0006).

## Sequences

### Desktop launch

```
Native app starts -> loads Rune UI and persisted local state
UI connects to configured/local server -> renders sessions
User actions call server APIs and native platform integrations
```

## Technical Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Desktop implementation | Rust/Rune workspace in `packages/desktop` | Native performance and shared desktop/web runtime |
| Web entry | `packages/desktop/apps/web` | Reuse desktop runtime in browser/WebGPU context |
| Shared web primitives | `packages/ui` | Reusable SolidJS component library for web surfaces |

## Risks and Unknowns

1. Desktop capability parity across macOS, Windows, Linux, and web entry varies by platform integration.
2. This checkout has no legacy `packages/app` or `packages/session-ui` packages; older SDLC references to them are historical.

## Out of Scope

- Terminal UI (see FEAT-0004).
- Server implementation (see FEAT-0006).
