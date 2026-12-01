# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

Running single service with database schema, sign-up, login and logout

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Sign up with email and password | 5 | backend-agent | US-014 |
| US-002 | Story | Log in and log out | 5 | backend-agent | US-001 |
| US-014 | Story | Persist all data reliably | 5 | backend-agent | US-015 |
| US-015 | Story | Run as one service with no paid dependencies | 3 | devops-agent | — |

## Sprint 2: Sprint 2

Secure sessions, profiles, posting, deleting own posts, and following

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-003 | Story | Sessions expire and passwords are protected | 3 | security-agent | US-002 |
| US-004 | Story | Edit my name and bio | 2 | backend-agent | US-002 |
| US-005 | Story | View member profile pages | 5 | frontend-agent | US-002 |
| US-006 | Story | Create a post | 3 | backend-agent | US-002 |
| US-007 | Story | Delete my own post | 2 | backend-agent | US-006 |
| US-008 | Story | Follow and unfollow members | 3 | backend-agent | US-005 |

## Sprint 3: Sprint 3

Home feed, likes, comments, responsive polish and documentation

Capacity: 20 points · Committed: 20

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-009 | Story | See a home feed of followed members' posts | 5 | backend-agent | US-006, US-008 |
| US-010 | Story | Like and unlike a post | 2 | backend-agent | US-006 |
| US-011 | Story | Comment on a post | 3 | backend-agent | US-006 |
| US-012 | Story | Delete my own comment | 2 | backend-agent | US-011 |
| US-013 | Story | Use Circle on phone and desktop | 5 | frontend-agent | US-009, US-010, US-011, US-005, US-004 |
| US-016 | Story | Setup and usage guide | 3 | devops-agent | US-015, US-003, US-009 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
