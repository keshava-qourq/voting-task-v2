<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Flask
- Django

## Decision Outcome

Chosen option: FastAPI 0.115, because The approved backend. One web service covers login with hashed passwords and token sessions, posts, likes, comments, follows and the feed, with server-side validation of all limits. No paid services or API keys.

## Consequences

Server-managed session tokens add a small sessions table and lookup per request, which is negligible at a few hundred users and gives immediate logout revocation and inactivity expiry.
<!-- sdlc:auto:end adr -->