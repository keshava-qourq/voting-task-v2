<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Azure
- GCP

## Decision Outcome

Chosen option: AWS, because The approved cloud. Runs the API as a single service beside managed RDS PostgreSQL with HTTPS, within the stated budget, with no other moving parts.

## Consequences

The SPA and API are served from two origins on AWS (CloudFront plus a separate API host), so CORS must allow the SPA origin and the token flow replaces cookies.
<!-- sdlc:auto:end adr -->