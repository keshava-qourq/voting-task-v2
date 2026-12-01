# Traceability Matrix

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start legend -->
Built from recorded links, not written by a model: requirement key → plan item (`source_stable_key`) → development ticket (`stable_key`) → the ticket's test steps → the last live deployment that started after the work finished. **AC tests** counts the story's acceptance criteria that have a test case, and those whose test cases all passed in the latest finished E2E run. **Tests** counts the tests written for the story, and **Result** how many last passed, how many failed and when, as of this page's generation; the Documentation tab shows them live.
<!-- sdlc:auto:end legend -->

<!-- sdlc:auto:start matrix -->
| Requirement | Epic | Title | Plan items | Sprint | Design | Code | Commits | Ticket | Test step | Tests | Result | AC tests | Deployed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US-001 | EPIC-001 | Sign up with email and password | US-001 | 1 | POST /auth/signup, api_backend, database, sessions, users, web_frontend | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-002 | EPIC-001 | Log in and log out | US-002 | 1 | GET /me, POST /auth/login, POST /auth/logout, api_backend, sessions, users, web_frontend | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-003 | EPIC-001 | Sessions expire and passwords are protected | US-003 | 2 | POST /auth/login, api_backend, database, sessions, users | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-004 | EPIC-002 | Edit my name and bio | US-004 | 2 | GET /me, PATCH /me, api_backend, users, web_frontend | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-005 | EPIC-002 | View member profile pages | US-005 | 2 | GET /users, GET /users/{id}, GET /users/{id}/posts, api_backend, database, follows, posts, users, web_frontend | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-006 | EPIC-003 | Create a post | US-006 | 2 | POST /posts, api_backend, posts, users, web_frontend | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-007 | EPIC-003 | Delete my own post | US-007 | 2 | DELETE /posts/{id}, api_backend, comments, likes, posts, web_frontend | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-008 | EPIC-004 | Follow and unfollow members | US-008 | 2 | DELETE /users/{id}/follow, POST /users/{id}/follow, api_backend, follows, users, web_frontend | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-009 | EPIC-004 | See a home feed of followed members' posts | US-009 | 3 | GET /feed, api_backend, comments, database, follows, likes, posts, users, web_frontend | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-010 | EPIC-005 | Like and unlike a post | US-010 | 3 | DELETE /posts/{id}/like, POST /posts/{id}/like, api_backend, likes, posts, web_frontend | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-011 | EPIC-006 | Comment on a post | US-011 | 3 | GET /posts/{id}/comments, POST /posts/{id}/comments, api_backend, comments, posts, users, web_frontend | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-012 | EPIC-006 | Delete my own comment | US-012 | 3 | DELETE /comments/{id}, api_backend, comments, web_frontend | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-013 | EPIC-007 | Use Circle on phone and desktop | US-013 | 3 | web_frontend | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-014 | EPIC-008 | Persist all data reliably | US-014 | 1 | api_backend, comments, database, follows, likes, posts, sessions, users | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-015 | EPIC-008 | Run as one service with no paid dependencies | US-015 | 1 | api_backend, database, web_frontend | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-016 | EPIC-009 | Setup and usage guide | US-016 | 3 | — | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
<!-- sdlc:auto:end matrix -->
