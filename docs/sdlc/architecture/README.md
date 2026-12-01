# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-OVERVIEW · approved · source: architecture:v1:summary

Circle is a lightweight social media web app made of a React 19 SPA, a FastAPI 0.115 API and a PostgreSQL 16 database, deployed on AWS. No external paid services or API keys are used.

- Members sign up and log in with email and password (bcrypt-hashed).
- Each member has a profile with a name and short bio.
- Members publish 280-character plain-text posts.
- Members like and comment on posts, and follow and unfollow others.
- The home feed shows followed members' posts newest-first.
- The SPA and API are served from two separate origins.
- All validation and authorization run server-side.
- PostgreSQL foreign keys with cascading deletes prevent orphaned likes and comments. They also keep follow and like relationships single.
- Architecture status: approved, version 1.
- The input lists the requirement keys US-001 to US-016 as known but does not say which architecture element serves which one.

**Related:** ARCH-COMP-WEB, ARCH-COMP-API, ARCH-COMP-DB, ARCH-AUTH

### ARCH-COMP-WEB · approved · source: architecture:v1:component:web_frontend

Circle Web SPA (React 19) is a responsive, mobile-first UI covering sign-up, login, feed, profiles, posting, likes, comments and follows.

- Stores the opaque session token and sends it as an Authorization: Bearer header on every request.
- Shows character counters.
- Renders all user text as plain text.
- Talks to the API on a separate origin.

**Related:** ARCH-COMP-API, ARCH-DEP-WEB, ARCH-TECH-FE

### ARCH-COMP-API · approved · source: architecture:v1:component:api_backend

Circle API Service (FastAPI 0.115) is a single web service exposing REST endpoints for accounts, sessions, profiles, posts, likes, comments, follows and the feed.

- Enforces all input limits and authorization.
- Handles plain text and hashes passwords.
- Manages opaque session tokens with inactivity expiry.

**Related:** ARCH-COMP-DB, ARCH-API-AUTH, ARCH-API-USERS, ARCH-API-POSTS, ARCH-DEP-API, ARCH-TECH-BE

### ARCH-COMP-DB · approved · source: architecture:v1:component:database

PostgreSQL Database (PostgreSQL 16) persists all application data and enforces data integrity rules.

- Persists accounts, profiles, posts, comments, likes, follows and session tokens.
- Enforces referential integrity and cascading deletes.
- Enforces uniqueness of follow and like relationships.

**Related:** ARCH-DATA, ARCH-DEP-DB, ARCH-TECH-DB

### ARCH-AUTH · approved · source: architecture:v1:summary; critical_path:Authenticated request with bearer token

Because the SPA and API are on separate origins, authentication uses server-side sessions with an opaque bearer token. The token is returned in the login response body.

- The frontend stores the token and sends Authorization: Bearer <token> on every request.
- The token is revoked on logout.
- The token also expires after an inactivity window. The input does not state the window length.
- Passwords are bcrypt-hashed.
- Login returns a generic error that does not reveal which field was wrong.
- Email is never returned in profile views.

**Related:** ARCH-COMP-WEB, ARCH-COMP-API, ARCH-CP-AUTHREQ, ARCH-CP-SIGNUP

### ARCH-DATA · approved · source: architecture:v1:entities

Six entities make up the data model: users, sessions, posts, comments, likes and follows.

- users: id, name, email, bio, password_hash, created_at
- sessions: token, user_id, created_at, last_activity_at
- posts: id, author_id, content, created_at
- comments: id, post_id, author_id, content, created_at
- likes: post_id, user_id, created_at
- follows: follower_id, followee_id, created_at
- Integrity rules from the architecture summary and decisions:
  - Foreign keys with cascading deletes leave no orphaned likes or comments.
  - A unique constraint on (post_id, user_id) allows at most one like per member per post.
  - Composite keys and uniqueness keep follow relationships single.
  - The feed is served by one indexed query.

**Related:** ARCH-COMP-DB

### ARCH-API-AUTH · approved · source: architecture:v1:endpoints (auth, me)

Endpoints for account creation, login, logout and the member's own profile.

- POST /auth/signup: Create an account and start a session. Validates name, email format, email uniqueness (case-insensitive) and password >= 8 chars.
- POST /auth/login: Log in with email and password. Returns a generic error without revealing which field was wrong.
- POST /auth/logout: Revoke the current session token on the server.
- GET /me: Return the logged-in member's profile.
- PATCH /me: Update own name (<=50) and bio (<=160). Rejects empty name or over-limit values.

**Related:** ARCH-COMP-API, ARCH-AUTH

### ARCH-API-USERS · approved · source: architecture:v1:endpoints (users, follow)

Endpoints for discovering members, viewing profiles and member posts, and following or unfollowing.

- GET /users: List all members, each linking to their profile, to find people to follow.
- GET /users/{id}: View a member's profile: name, bio, follower and following counts, is_following flag. Email is never returned.
- GET /users/{id}/posts: A member's posts, newest first, with like and comment counts.
- POST /users/{id}/follow: Follow a member immediately. Idempotent, refuses following self.
- DELETE /users/{id}/follow: Unfollow a member immediately so their posts leave the feed.

**Related:** ARCH-COMP-API, ARCH-DATA

### ARCH-API-POSTS · approved · source: architecture:v1:endpoints (feed, posts, likes, comments)

Endpoints for the home feed, posts, likes and comments.

- GET /feed: Home feed: posts from followed members and self, newest first, paginated, with author, time, like count, comment count and liked_by_me.
- POST /posts: Create a plain-text post of 1 to 280 characters.
- DELETE /posts/{id}: Delete own post; cascades comments and likes. Refuses others' posts.
- POST /posts/{id}/like: Like a post. Idempotent, at most one like per member.
- DELETE /posts/{id}/like: Remove own like.
- GET /posts/{id}/comments: Comments under a post, oldest first.
- POST /posts/{id}/comments: Add a plain-text comment of 1 to 280 characters.
- DELETE /comments/{id}: Delete own comment; comment count decreases. Refuses others' comments.

**Related:** ARCH-COMP-API, ARCH-DATA, ARCH-CP-FEED, ARCH-CP-DELETE, ARCH-CP-LIKE

### ARCH-CP-SIGNUP · approved · source: architecture:v1:critical_path:Sign up and land on home feed

A visitor signs up and lands on the home feed with a session already started.

- Visitor submits name, email and password.
- Server validates:
  - name non-empty (<=50)
  - valid email format
  - unused email (case-insensitive)
  - password length >= 8
- Server hashes the password and creates the account.
- Server issues an opaque session token and returns it with the user.
- Frontend stores the token and routes to the home feed.

**Related:** ARCH-API-AUTH, ARCH-AUTH

### ARCH-CP-AUTHREQ · approved · source: architecture:v1:critical_path:Authenticated request with bearer token

Every member action is authenticated by looking up the bearer token's session on the server.

- Every member action sends Authorization: Bearer <token>.
- Server looks up the session.
- Missing, expired or revoked tokens are rejected with 401.
- On success, server refreshes last-activity to enforce inactivity expiry.

**Related:** ARCH-AUTH, ARCH-DATA

### ARCH-CP-FEED · approved · source: architecture:v1:critical_path:Home feed of followed members newest first

The feed returns posts by the member and the members they follow, newest first, with cursor pagination.

- Member requests the feed.
- Server returns posts authored by the member or by members they follow, newest first.
- Each post includes author, time, like count, comment count and whether the viewer liked it.
- Cursor pagination loads older posts.
- Version note: the project description says the feed shows posts from followed users. The architecture (feed endpoint and critical path) also includes the member's own posts. Both versions are recorded here.

**Related:** ARCH-API-POSTS, ARCH-API-USERS

### ARCH-CP-DELETE · approved · source: architecture:v1:critical_path:Delete own post with cascade

A member deletes their own post and the database cascades removal of its comments and likes.

- Member confirms deletion of a post they authored.
- Server verifies ownership and refuses others' posts.
- Server deletes the post.
- PostgreSQL cascades remove its comments and likes, so no orphans remain.

**Related:** ARCH-API-POSTS, ARCH-DATA

### ARCH-CP-LIKE · approved · source: architecture:v1:critical_path:Like and unlike a post idempotently

Likes are idempotent because a database unique constraint allows at most one like per member per post.

- Member toggles a like.
- The unique constraint on (post_id, user_id) ensures at most one like per member per post.
- Repeated likes never double-count.

**Related:** ARCH-API-POSTS, ARCH-DATA

### ARCH-DEP-WEB · approved · source: architecture:v1:deployment_node:Web SPA Hosting

The SPA is hosted as a React static site on AWS.

- Node: Web SPA Hosting.
- Technology: React static site, with S3 + CloudFront for the SPA origin.
- Serves static assets.

**Related:** ARCH-COMP-WEB

### ARCH-DEP-API · approved · source: architecture:v1:deployment_node:Circle API Service

The API runs as a container on AWS.

- Node: Circle API Service.
- Technology: FastAPI 0.115 container, Python 3.12 (uvicorn).
- Runs as a single service beside the managed database with HTTPS (per the cloud decision).

**Related:** ARCH-COMP-API

### ARCH-DEP-DB · approved · source: architecture:v1:deployment_node:PostgreSQL Database

The database runs on Amazon RDS for PostgreSQL 16.

- Node: PostgreSQL Database.
- Technology: Amazon RDS for PostgreSQL 16.

**Related:** ARCH-COMP-DB

### ARCH-TECH-FE · approved · source: architecture:v1:technology_decision:Frontend

Frontend: React 19, the approved choice. Alternatives considered: Vue, Svelte.

- Drives the handful of responsive screens.
- Updates the feed in place when members like, comment or delete.
- Stores the opaque token and sends it as a bearer header to the separate API origin.

**Related:** ARCH-COMP-WEB

### ARCH-TECH-BE · approved · source: architecture:v1:technology_decision:Backend

Backend: FastAPI 0.115, the approved choice. Alternatives considered: Flask, Django.

- One web service covers login with hashed passwords and token sessions, posts, likes, comments, follows and the feed.
- Server-side validation of all limits.
- No paid services or API keys.

**Related:** ARCH-COMP-API

### ARCH-TECH-DB · approved · source: architecture:v1:technology_decision:Database

Database: PostgreSQL 16, the approved choice. Alternatives considered: MySQL, SQLite.

- The relational model fits users, posts, comments, likes and follows.
- Foreign keys with cascade and composite keys enforce the no-orphan and single-relationship rules.
- The feed is one indexed query.

**Related:** ARCH-COMP-DB, ARCH-DATA

### ARCH-TECH-CLOUD · approved · source: architecture:v1:technology_decision:Cloud

Cloud: AWS, the approved choice. Alternatives considered: Azure, GCP.

- Runs the API as a single service beside managed RDS PostgreSQL with HTTPS.
- Within the stated budget.
- No other moving parts.

**Related:** ARCH-DEP-WEB, ARCH-DEP-API, ARCH-DEP-DB
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web_frontend | Circle Web SPA | React 19 | Responsive mobile-first UI for sign-up, login, feed, profiles, posting, likes, comments and follows. Stores the opaque session token and sends it as a bearer header. Shows character counters and renders all user text as plain text. | api_backend |
| api_backend | Circle API Service | FastAPI 0.115 | Single web service exposing REST endpoints for accounts, sessions, profiles, posts, likes, comments, follows and the feed. Enforces all input limits, authorization, plain-text handling and password hashing. Manages opaque session tokens with inactivity expiry. | database |
| database | PostgreSQL Database | PostgreSQL 16 | Persists accounts, profiles, posts, comments, likes, follows and session tokens. Enforces referential integrity, cascading deletes and uniqueness of follow and like relationships. | — |

```mermaid
graph TD
  c_web_frontend["Circle Web SPA"]
  c_api_backend["Circle API Service"]
  c_database["PostgreSQL Database"]
  c_web_frontend --> c_api_backend
  c_api_backend --> c_database
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Sign up and land on home feed

Visitor submits name, email and password. Server validates name non-empty (<=50), valid email format, unused email (case-insensitive) and password length >= 8, hashes the password, creates the account, issues an opaque session token and returns it with the user. Frontend stores the token and routes to the home feed.

- **Components:** web_frontend, api_backend, database
- **Modules:** auth_router, user_service, password_hasher, session_service
- **Key functions:** signup(name, email, password), validate_signup(payload), hash_password(password), create_session(user_id)

```mermaid
sequenceDiagram
  participant U as SPA
  participant A as API
  participant D as DB
  U->>A: POST /auth/signup name email password
  A->>A: validate fields and password length
  A->>D: SELECT user by lower(email)
  D-->>A: none found
  A->>A: hash password
  A->>D: INSERT user
  A->>D: INSERT session token
  A-->>U: 201 token and user
  U->>U: store token and go to feed
```

### Authenticated request with bearer token

Every member action sends Authorization: Bearer <token>. The server looks up the session, rejects missing/expired/revoked tokens with 401, and on success refreshes last-activity to enforce inactivity expiry.

- **Components:** web_frontend, api_backend, database
- **Modules:** auth_dependency, session_service
- **Key functions:** get_current_user(authorization), validate_session(token), touch_session(token)

```mermaid
sequenceDiagram
  participant U as SPA
  participant A as API
  participant D as DB
  U->>A: GET /feed Authorization Bearer token
  A->>D: SELECT session by token
  D-->>A: session with last_activity
  A->>A: check not expired
  A->>D: UPDATE last_activity
  A-->>U: 200 feed page
```

### Home feed of followed members newest first

Member requests the feed. Server returns posts authored by the member or by members they follow, newest first, each with author, time, like count, comment count and whether the viewer liked it, paginated with a cursor for loading older posts.

- **Components:** web_frontend, api_backend, database
- **Modules:** feed_router, feed_service
- **Key functions:** get_feed(user_id, cursor, limit), build_feed_query(user_id)

```mermaid
sequenceDiagram
  participant U as SPA
  participant A as API
  participant D as DB
  U->>A: GET /feed cursor limit
  A->>D: SELECT posts from self and followed ordered by created_at desc
  D-->>A: posts with counts
  A-->>U: 200 posts and next cursor
```

### Delete own post with cascade

Member confirms deletion of a post they authored. Server verifies ownership, refuses others' posts, and deletes the post. PostgreSQL cascades remove its comments and likes so no orphans remain.

- **Components:** web_frontend, api_backend, database
- **Modules:** posts_router, post_service, auth_dependency
- **Key functions:** delete_post(user_id, post_id), assert_owner(user_id, post)

```mermaid
sequenceDiagram
  participant U as SPA
  participant A as API
  participant D as DB
  U->>A: DELETE /posts/id Authorization Bearer token
  A->>D: SELECT post by id
  D-->>A: post with author_id
  A->>A: verify author_id equals user
  A->>D: DELETE post cascades comments and likes
  A-->>U: 204 deleted
```

### Like and unlike a post idempotently

Member toggles a like. A unique constraint on (post_id, user_id) ensures at most one like per member per post, so repeated likes never double-count.

- **Components:** web_frontend, api_backend, database
- **Modules:** likes_router, like_service
- **Key functions:** like_post(user_id, post_id), unlike_post(user_id, post_id)

```mermaid
sequenceDiagram
  participant U as SPA
  participant A as API
  participant D as DB
  U->>A: POST /posts/id/like Bearer token
  A->>D: INSERT like on conflict do nothing
  D-->>A: result
  A->>D: SELECT like count
  A-->>U: 200 liked true and count
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Web SPA Hosting | React static site (S3 + CloudFront for the SPA origin) | Static assets | CDN-served, no scaling needed | dev |
| Circle API Service | FastAPI 0.115 container | Python 3.12 (uvicorn) | Single instance; sized for a few hundred users | dev |
| PostgreSQL Database | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | Single managed instance | dev |

| Source | Target | Protocol |
|---|---|---|
| Web SPA Hosting | Circle API Service | HTTPS |
| Circle API Service | PostgreSQL Database | TLS (PostgreSQL wire protocol) |

```mermaid
graph LR
  n_Web_SPA_Hosting["Web SPA Hosting<br/>React static site (S3 + CloudFront for the SPA origin)"]
  n_Circle_API_Service["Circle API Service<br/>FastAPI 0.115 container"]
  n_PostgreSQL_Database["PostgreSQL Database<br/>Amazon RDS for PostgreSQL 16"]
  n_Web_SPA_Hosting -->|"HTTPS"| n_Circle_API_Service
  n_Circle_API_Service -->|"TLS (PostgreSQL wire protocol)"| n_PostgreSQL_Database
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
