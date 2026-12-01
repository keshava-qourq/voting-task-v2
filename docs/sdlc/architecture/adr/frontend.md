<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue
- Svelte

## Decision Outcome

Chosen option: React 19, because The approved frontend. Drives the handful of responsive screens and updates the feed in place when members like, comment or delete, storing the opaque token and sending it as a bearer header to the separate API origin.

## Consequences

A SPA needs client-side routing and guards to redirect unauthenticated users to login; built as a mobile-first responsive layout to meet the 360 px requirement without a native app.
<!-- sdlc:auto:end adr -->