# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: plan:EPIC-001

Open email-and-password sign-up and login for a small private group of up to a few hundred users.

- Goal: members can sign up, log in and log out, with expiring sessions and protected passwords.
- Assumptions: sign-up is open with no invite or approval.
- Assumptions: no email verification and no emailed password reset in v1.
- Assumptions: only name, email and bio are stored about a person.
- Assumptions: no specific regulatory regime applies.
- The session mechanism is left to the implementation; only the observable outcomes are required.

**Related:** US-001, US-002, US-003

### EPIC-002 · approved · source: plan:EPIC-002

Each member has a profile with a name and short bio, visible to logged-in members only.

- Only name, email and bio are stored.
- The email is not shown on profile pages.

**Related:** US-004, US-005

### EPIC-003 · approved · source: plan:EPIC-003

Members publish short plain-text posts of up to 280 characters and can delete their own.

- No images, hashtags, direct messages or notifications in v1.
- No moderation or reporting in v1; members can only delete their own content.

**Related:** US-006, US-007

### EPIC-004 · approved · source: plan:EPIC-004

Members follow and unfollow each other, and the home feed shows followed members' posts newest first.

- Follow and unfollow take effect immediately with no approval.

**Related:** US-008, US-009

### EPIC-005 · approved · source: plan:EPIC-005

Members can like and unlike posts.

- Likes are not part of comments in v1.

**Related:** US-010

### EPIC-006 · approved · source: plan:EPIC-006

Members comment on posts in plain text up to 280 characters and can delete their own comments.

- Comments are plain text, 1 to 280 characters.

**Related:** US-011, US-012

### EPIC-007 · approved · source: plan:EPIC-007

Circle is a mobile-first responsive web app that works on phone and desktop.

- Native mobile apps are out of scope.

**Related:** US-013

### EPIC-008 · approved · source: plan:EPIC-008

All data is persisted in PostgreSQL, and the product runs as one web service with no paid external dependencies.

- Persisted data: accounts, profiles, posts, comments, likes and follows.
- The service serves pages and API together, with no external paid services or API keys.
- Scale is a few hundred users; no further performance targets.
- No deadline or hard constraint has been stated.

**Related:** US-014, US-015

### EPIC-009 · approved · source: plan:EPIC-009

Basic documentation for the operator and for members.

- Covers setup, running and using Circle.

**Related:** US-016
<!-- sdlc:auto:end narrative -->
