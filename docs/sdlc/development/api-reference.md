# API Reference

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start endpoints -->
| Method | Path | Handler | Source | Summary |
|---|---|---|---|---|
| POST | /auth/login | login | `backend/app/auth.py:130` | — |
| GET | /auth/me | me | `backend/app/auth.py:138` | — |
| GET | /health | health | `backend/app/main.py:87` | Liveness probe, and the only route here that is not a stub. |
<!-- sdlc:auto:end endpoints -->

<!-- sdlc:auto:start drift -->
**Designed but missing:**

- DELETE /comments/{id}
- DELETE /posts/{id}
- DELETE /posts/{id}/like
- DELETE /users/{id}/follow
- GET /feed
- GET /me
- GET /posts/{id}/comments
- GET /users
- GET /users/{id}
- GET /users/{id}/posts
- PATCH /me
- POST /auth/logout
- POST /auth/signup
- POST /posts
- POST /posts/{id}/comments
- POST /posts/{id}/like
- POST /users/{id}/follow

**Code only:**

- GET /auth/me
<!-- sdlc:auto:end drift -->

<!-- sdlc:auto:start source -->
Generated from commit `87419d9`
<!-- sdlc:auto:end source -->
