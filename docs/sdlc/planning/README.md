# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Open email-and-password sign-up and login for a small private group of up to a few hundred users. The session mechanism is left to the implementation; only observable outcomes are required.

- Goal: accounts and sign-in for a small private group.
- Assumptions stated in the epic:
  - Sign-up is open, with no invite or approval.
  - No email verification.
  - No emailed password reset in v1.
  - Only name, email and bio are stored about a person.
  - No specific regulatory regime applies.
- Planned effort: 13 story points across 3 stories.
- Roles: backend-agent (US-001, US-002) and security-agent (US-003).

**Related:** US-001, US-002, US-003

### EPIC-002 · approved · source: planning:EPIC-002

Each member has a profile with a name and short bio. Profiles are visible to logged-in members only.

- Goal: member profiles with name and short bio.
- Constraints stated in the epic:
  - Only name, email and bio are stored.
  - Email is not shown on profile pages.
- Planned effort: 7 story points across 2 stories.
- Roles: backend-agent (US-004) and frontend-agent (US-005).

**Related:** US-004, US-005

### EPIC-003 · approved · source: planning:EPIC-003

Members publish short plain-text posts of up to 280 characters. Members can only delete their own content.

- Goal: short plain-text posts.
- Out of scope in v1, per the epic:
  - Images
  - Hashtags
  - Direct messages
  - Notifications
  - Moderation and reporting
- Planned effort: 5 story points across 2 stories.
- Role: backend-agent.

**Related:** US-006, US-007

### EPIC-004 · approved · source: planning:EPIC-004

Members follow and unfollow each other with immediate effect and no approval. The home feed shows posts from followed members, newest first.

- Goal: follow relationships and a home feed.
- Planned effort: 8 story points across 2 stories.
- Role: backend-agent.

**Related:** US-008, US-009

### EPIC-005 · approved · source: planning:EPIC-005

Members can like posts. Likes are not part of comments in v1.

- Goal: likes on posts.
- Planned effort: 2 story points across 1 story.
- Role: backend-agent.

**Related:** US-010

### EPIC-006 · approved · source: planning:EPIC-006

Members comment on posts with plain text up to 280 characters and can delete their own comments.

- Goal: plain-text comments on posts, with deletion of one's own comments.
- Planned effort: 5 story points across 2 stories.
- Role: backend-agent.

**Related:** US-011, US-012

### EPIC-007 · approved · source: planning:EPIC-007

The phone experience is a mobile-first responsive web app. Native mobile apps are out of scope.

- Goal: all screens work on phone and desktop browsers.
- Out of scope: native mobile apps.
- Planned effort: 5 story points across 1 story.
- Role: frontend-agent.

**Related:** US-013

### EPIC-008 · approved · source: planning:EPIC-008

Accounts, profiles, posts, comments, likes and follows are persisted in PostgreSQL. The product runs as a single web service that serves pages and API together, with no external paid services or API keys.

- Goal: reliable persistence and simple deployment.
- Scale: a few hundred users, with no further performance targets.
- No deadline or hard constraint has been stated.
- Planned effort: 8 story points across 2 stories.
- Roles: backend-agent (US-014) and devops-agent (US-015).

**Related:** US-014, US-015

### EPIC-009 · approved · source: planning:EPIC-009

Basic documentation for the operator and for members.

- Goal: a basic setup and usage guide.
- Planned effort: 3 story points across 1 story.
- Role: devops-agent.

**Related:** US-016

### SPRINT-1 · approved · source: plan:SPRINT-1

Sprint 1 aims to deliver a running single service with the database schema, sign-up, login and logout. Capacity is 20 points.

- Plan: version 1, approved.
- Goal: running single service with database schema, sign-up, login and logout.
- Capacity: 20.
- The input does not list which items are assigned to this sprint, so none are linked here.

### SPRINT-2 · approved · source: plan:SPRINT-2

Sprint 2 aims to deliver secure sessions, profiles, posting, deleting own posts, and following. Capacity is 20 points.

- Plan: version 1, approved.
- Goal: secure sessions, profiles, posting, deleting own posts, and following.
- Capacity: 20.
- The input does not list which items are assigned to this sprint, so none are linked here.

### SPRINT-3 · approved · source: plan:SPRINT-3

Sprint 3 aims to deliver the home feed, likes, comments, responsive polish and documentation. Capacity is 20 points.

- Plan: version 1, approved.
- Goal: home feed, likes, comments, responsive polish and documentation.
- Capacity: 20.
- The input does not list which items are assigned to this sprint, so none are linked here.
- Total sprint capacity is 60 points against 56 story points in the plan.
<!-- sdlc:auto:end narrative -->
