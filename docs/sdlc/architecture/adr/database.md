<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL
- SQLite

## Decision Outcome

Chosen option: PostgreSQL 16, because The approved database. Relational model fits users, posts, comments, likes and follows; foreign keys with cascade and composite keys enforce no-orphan and single-relationship rules; the feed is one indexed query.

## Consequences

Needs the citext extension for case-insensitive email uniqueness; requires a managed instance but needs no extra search or cache service at this scale.
<!-- sdlc:auto:end adr -->