# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-001 · approved · source: requirements:technology-stack

The product owner approved the technology stack. Design must use exactly these choices, with no substitutions.

- Backend: FastAPI 0.115
  - One web service handling email/password login with hashed passwords and session cookies, plus posts, likes, comments, follows and the feed.
  - Needs no paid services or API keys.
  - Validates the 280-character limit on posts and comments on the server.
  - Can serve the React app from the same deployable service.
  - A few hundred users is far below any limit it would hit.
- Cloud: AWS
  - The only cloud on the list.
  - Runs Circle as one web service next to a managed PostgreSQL database, with HTTPS.
  - Matches the single-service, no-external-services requirement.
  - The $500 budget is stated as more than enough for a few hundred users.
- Database: PostgreSQL 16
  - The data is relational: users, posts, comments, likes and follows.
  - The home feed is one query (posts from followed users, newest first).
  - Keeps links consistent, e.g. deleting a post also removes its comments and likes.
  - Named explicitly; needs no extra service at a few hundred users.
- Frontend: React 19
  - Handles a handful of screens (sign up, log in, profile, feed, post with likes and comments) on phones and desktops.
  - Updates the feed when someone likes, comments or deletes.
  - The only frontend option on the platform's list; fits the mobile-first responsive web app.

**Related:** REQ-002, NFR-015

### REQ-002 · approved · source: requirements:services

Circle runs as one web service that serves pages and API together, backed by a PostgreSQL database.

- Single deployable web service serving both the web pages and the API.
- PostgreSQL database holds accounts, posts, comments, likes and follows.
- Hosted on AWS as one web service next to a managed PostgreSQL database, with HTTPS.
- No external paid services or third-party API keys.
- Sized for up to a few hundred users; no further performance targets.

**Related:** REQ-001, REQ-010, NFR-011, NFR-015

### REQ-003 · approved · source: requirements:scope

Scope covers a plain-text social app with open sign-up, following, feed, likes and comments. Native apps are explicitly excluded.

In scope:
- Email and password sign-up and login
- Member profile with name and short bio
- Short text posts (280 characters)
- Home feed of followed users' posts, newest first
- Follow and unfollow other members
- Likes on posts
- Comments on posts (280 characters)
- Delete your own posts and comments
- Profile pages viewable by logged-in members
- Phone and desktop responsive layout
- Stored posts, comments, follows and accounts
- Basic setup and usage documentation

Scope boundaries and conditions:
- Open sign-up with no invite required
- Plain text only: no images, hashtags or direct messages
- Follows take effect immediately, no approval
- Profiles visible to logged-in users only
- No email verification or emailed password reset
- Only name, email and bio are stored
- No external paid services or API keys

Out of scope (do not design or build):
- Native mobile apps. The phone experience is a responsive web app.

**Related:** NFR-009, NFR-014, NFR-019, NFR-020

### REQ-004 · approved · source: requirements:feature-group:sign-in-and-accounts

Visitors can sign up and members can log in and out. Sessions expire after inactivity and passwords are stored safely.

- Sign up: a visitor creates an account with name, email and password.
  - No invite, approval or email check is needed.
  - Missing or invalid fields and emails already in use are explained clearly.
  - The new member lands on their home feed.
- Log in and log out: members log in with email and password and can log out.
  - A wrong login gives a generic message.
  - Anyone not logged in is sent to the login page.
- Session expiry and password safety: logins expire after a period of inactivity.
  - Passwords are stored safely.
  - The login page offers no emailed reset.

**Related:** NFR-001, NFR-002, NFR-003, NFR-004, NFR-005, NFR-008, NFR-020

### REQ-005 · approved · source: requirements:feature-group:home-feed

Members see a home feed, write posts of up to 280 characters, and delete their own posts.

- Home feed: shows posts from followed members and the member's own posts, newest first.
  - Each post shows author, time, like count and comment count.
  - Older posts can be loaded.
  - An empty feed suggests finding members to follow.
- Create a post: plain text, up to 280 characters.
  - The member sees how many characters remain.
  - Empty or too-long posts are refused with a message.
- Delete own post: members can delete their own posts after confirming.
  - The post disappears from all feeds and profiles along with its likes and comments.
  - Other people's posts cannot be deleted.

**Related:** NFR-008, NFR-006, NFR-007, NFR-012

### REQ-006 · approved · source: requirements:feature-group:posts-likes-and-comments

Members like and unlike posts, comment on posts, and delete their own comments.

- Like and unlike posts: members like a post, or click again to remove their like.
  - The like count updates.
  - Each member counts at most once per post.
- Comment on posts: plain-text comments of up to 280 characters under a post.
  - Comments show name and time, oldest first.
  - The comment count updates.
- Delete own comment: members can delete their own comments.
  - The comment count goes down.
  - Other people's comments cannot be deleted.

**Related:** NFR-006, NFR-007, NFR-008, NFR-012

### REQ-007 · approved · source: requirements:feature-group:profiles-and-following

Members browse a member list, view profile pages and follow or unfollow others.

- Member list: members can browse a list of all members, each linking to their profile, to find people to follow.
- View profile pages: logged-in members see another member's name, bio, follower and following counts, and their posts newest first.
  - Email addresses are not shown.
- Follow and unfollow: immediate effect and no approval.
  - Following yourself is not possible.
  - Repeated follows create only one relationship.

**Related:** NFR-004, NFR-009, NFR-010, NFR-012

### REQ-008 · approved · source: requirements:feature-group:my-profile

Members can edit their own name and short bio.

- Edit name and bio: members update their name (up to 50 characters) and short bio (up to 160 characters).
- Invalid changes are rejected with a message.
- Text is shown as plain text.

**Related:** NFR-007, NFR-008

### REQ-009 · approved · source: requirements:feature-group:layout-and-devices

Every screen works on a phone and reads well on desktop.

- Phone and desktop layout: every screen works on a 360 px phone without sideways scrolling or zooming.
- Screens read well on desktop.
- Controls are big enough to tap.

**Related:** NFR-013, NFR-014

### REQ-010 · approved · source: requirements:feature-group:running-circle

Data is saved in a database, Circle deploys as a single service, and a basic setup and usage guide is provided.

- Saved data: accounts, posts, comments, likes and follows are saved in a database and kept after restarts.
  - Only name, email and bio are stored about a person.
- Single service deployment: one service serves pages and API, with a PostgreSQL database.
  - Needs no paid external services or API keys.
- Setup and usage guide: a basic guide explains how to:
  - set up and start Circle
  - handle a forgotten password
  - use posting, liking, commenting, following and deleting
  - The guide also lists the v1 limits.

**Related:** REQ-002, NFR-009, NFR-011, NFR-015, NFR-016, NFR-018

### NFR-001 · approved · source: requirements:NFR-001

Security: passwords are stored only as salted one-way hashes.

- Member passwords are never stored as readable text.
- An administrator inspecting stored account data cannot read them.

**Related:** REQ-004

### NFR-002 · approved · source: requirements:NFR-002

Security: sessions expire after inactivity.

- A member inactive beyond the configured session lifetime is asked to log in again on their next page or action request.

**Related:** REQ-004

### NFR-003 · approved · source: requirements:NFR-003

Security: logging out ends access to member content.

- Logging out ends the session.
- The back button or a saved page link does not show member content until the member logs in again.

**Related:** REQ-004

### NFR-004 · approved · source: requirements:NFR-004

Security: member content is available only to logged-in users.

- Every feed, profile, post page and member action is refused to anyone not logged in.
- They are sent to the login page and shown no member content or profile data.

**Related:** REQ-004, REQ-007

### NFR-005 · approved · source: requirements:NFR-005

Security: failed logins show one generic message.

- The message does not reveal whether the email or the password was wrong.

**Related:** REQ-004

### NFR-006 · approved · source: requirements:NFR-006

Security: only authors can delete their own posts and comments.

- The delete option is not offered to others.
- Any attempt to delete by any other means is refused by the server.

**Related:** REQ-005, REQ-006

### NFR-007 · approved · source: requirements:NFR-007

Security: user text is always shown as plain text.

- Names, bios, posts and comments containing markup or links are displayed as plain text.
- No formatting, images or script execution.

**Related:** REQ-005, REQ-006, REQ-008

### NFR-008 · approved · source: requirements:NFR-008

Security: input limits are enforced on the server, not only on screen.

- Name: up to 50 characters.
- Bio: up to 160 characters.
- Posts and comments: 1 to 280 characters, not blank.
- Password: minimum 8 characters.
- Target: name 50, bio 160, post and comment 280 characters; password at least 8 characters.

**Related:** REQ-004, REQ-005, REQ-006, REQ-008

### NFR-009 · approved · source: requirements:NFR-009

Privacy: only name, email and bio are held about a person.

- Apart from the password hash, only name, email and bio are stored.
- The email address is not shown on profile pages.

**Related:** REQ-003, REQ-007, REQ-010

### NFR-010 · approved · source: requirements:NFR-010

Privacy: profiles are visible to logged-in members only.

- Anyone else who opens a profile link is sent to the login page.

**Related:** REQ-007

### NFR-011 · approved · source: requirements:NFR-011

Availability: data survives service restarts.

- Accounts, posts, comments, likes and follows are kept in the database.
- They are still present after the service is restarted.

**Related:** REQ-002, REQ-010

### NFR-012 · approved · source: requirements:NFR-012

Maintainability: no orphaned data and no duplicate relationships.

- Deleting a post leaves no orphaned comments or likes.
- A member can have only one follow of another member and one like per post, even if requests are repeated.

**Related:** REQ-005, REQ-006, REQ-007

### NFR-013 · approved · source: requirements:NFR-013

Usability: all screens work on phone and desktop.

- All screens work on a 360 px wide phone without horizontal scrolling or zooming.
- On desktop, content is laid out readably and not stretched across the full width.
- Buttons and links are large enough to tap reliably.
- Target: 360 px minimum screen width.

**Related:** REQ-009

### NFR-014 · approved · source: requirements:NFR-014

Compatibility: a responsive web app, not native.

- Circle works in phone and desktop browsers as a mobile-first responsive web app.

**Related:** REQ-003, REQ-009

### NFR-015 · approved · source: requirements:NFR-015

Maintainability: a single service with no paid dependencies.

- One service serves both the web pages and its API, backed by a PostgreSQL database.
- No external paid service or third-party API key is needed.

**Related:** REQ-001, REQ-002, REQ-010

### NFR-016 · approved · source: requirements:NFR-016

Security: secrets appear only as placeholders.

- Documentation and sample configuration show secrets, such as the database password, only as placeholders.
- Real values are never shown.

**Related:** REQ-010

### NFR-017 · approved · source: requirements:NFR-017

Scalability: sized for a few hundred users.

- Built for a small private group of up to a few hundred users.
- No further performance or scaling targets are set.
- Target: up to a few hundred users.

**Related:** REQ-002

### NFR-018 · approved · source: requirements:NFR-018

Maintainability: the setup guide covers limits and forgotten passwords.

- An operator on a clean machine can set up the database, start Circle and sign up the first member.
- The guide states the v1 limits.
- The guide explains how an operator can handle a forgotten password.

**Related:** REQ-010

### NFR-019 · approved · source: requirements:NFR-019

Compliance (accepted risk): no specific regulatory regime applies in v1.

- Moderation, reporting and age gating are deliberately left out of v1.
- Members can only delete their own content.

**Related:** REQ-003

### NFR-020 · approved · source: requirements:NFR-020

Security (accepted risk): no email verification or emailed reset in v1.

- Email verification and emailed password reset are deliberately left out of v1.
- Sign-up is open with no invite or approval step.

**Related:** REQ-003, REQ-004
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-01

**Capabilities in scope:** Email and password sign-up and login, Member profile with name and short bio, Short text posts (280 characters), Home feed of followed users' posts, newest first, Follow and unfollow other members, Likes on posts, Comments on posts (280 characters), Delete your own posts and comments, Profile pages viewable by logged-in members, Phone and desktop responsive layout, Stored posts, comments, follows and accounts, Basic setup and usage documentation, Open sign-up with no invite required, Plain text only: no images, hashtags or direct messages, Follows take effect immediately, no approval, Profiles visible to logged-in users only, No email verification or emailed password reset, Only name, email and bio are stored, No external paid services or API keys

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | You want a single web service that handles email/password login with hashed passwords and session cookies, plus posts, likes, comments, follows and the feed. FastAPI covers all of that with no paid services or API keys. It validates the 280-character limit on posts and comments on the server, and it can serve the React app from the same deployable service. A few hundred users is far below any limit it would hit. |
| cloud | AWS | AWS is the only cloud on the list. It can run Circle as one web service next to a managed PostgreSQL database, with HTTPS and no other moving parts. That matches your single-service, no-external-services requirement. Your $500 budget is more than enough for a few hundred users. |
| database | PostgreSQL | Your data is relational: users, posts, comments, likes and follows. The home feed is one query, which gets posts from followed users, newest first. PostgreSQL keeps those links consistent. For example, deleting a post also removes its comments and likes. You named it explicitly, and it needs no extra service at a few hundred users. |
| frontend | React | Circle is a handful of screens (sign up, log in, profile, feed, post with likes and comments) that need to work well on phones and desktops. React handles the feed updating when someone likes, comments or deletes. It is also the only frontend option on the platform's list, and it fits the mobile-first, responsive web app you confirmed. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Accounts and sign-in

Open email-and-password sign-up and login for a small private group (up to a few hundred users). Assumptions: sign-up is open with no invite or approval; there is no email verification and no emailed password reset in v1; only name, email and bio are stored about a person; no specific regulatory regime applies. Session mechanism is left to the implementation; only the observable outcomes are required.

### US-001: Sign up with email and password

**Priority:** critical

> As a visitor, I want to create an account with my name, email and a password, so that I can join Circle without needing an invite.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I am not logged in and am on the sign-up page | I submit a name, a valid unused email and a password that meets the minimum length | an account is created, I am logged in and I land on my home feed |
| AC-002 | an account already exists for an email address | I try to sign up with that same email (in any letter case) | no account is created and I see a message that the email is already registered |
| AC-003 | I am on the sign-up page | I submit a missing name, an invalid email format or a password shorter than 8 characters | the account is not created and I see a clear message for each invalid field |
| AC-004 | sign-up is open | I sign up | no invite code, approval step or email verification is required |

### US-002: Log in and log out

**Priority:** critical

> As a member, I want to log in with my email and password and log out when I'm done, so that only I can act as me on Circle.

| ID | Given | When | Then |
|---|---|---|---|
| AC-005 | I have an account | I submit my correct email and password | I am logged in and see my home feed |
| AC-006 | I have an account | I submit a wrong password or an unknown email | I am not logged in and see a generic message that does not reveal which of the two was wrong |
| AC-007 | I am logged in | I choose log out | my session ends and using the back button or a saved page link does not give access to member content until I log in again |
| AC-008 | I am not logged in | I request any feed, profile or post page or any member action | I am sent to the login page and no member content is shown |

### US-003: Sessions expire and passwords are protected

**Priority:** high

> As a member, I want my login to expire after a period of inactivity and my password to be stored safely, so that my account stays secure on shared or lost devices.

| ID | Given | When | Then |
|---|---|---|---|
| AC-009 | I am logged in and have been inactive beyond the configured session lifetime | I next request a page or action | I am asked to log in again |
| AC-010 | accounts exist in the database | an administrator inspects the stored account data | passwords appear only as salted one-way hashes, never as readable text |
| AC-011 | v1 has no emailed password reset | a member cannot remember their password | the login page does not offer an email reset, and the setup documentation states how an operator can handle a forgotten password |

## EPIC-002: Member profiles

Each member has a profile with a name and short bio. Profiles are visible to logged-in members only. Only name, email and bio are stored; the email is not shown on profile pages.

### US-004: Edit my name and bio

**Priority:** high

> As a member, I want to set and update my name and short bio, so that other members know who I am.

| ID | Given | When | Then |
|---|---|---|---|
| AC-012 | I am logged in | I save a non-empty name up to 50 characters and a bio up to 160 characters | my profile shows the new values |
| AC-013 | I am editing my profile | I submit an empty name or a name or bio over the limit | the change is rejected with a clear message and my existing profile is unchanged |
| AC-014 | I am editing my profile | I enter text containing markup characters | it is displayed as plain text and not interpreted |

### US-005: View member profile pages

**Priority:** high

> As a member, I want to view another member's profile and their posts, so that I can decide whether to follow them.

| ID | Given | When | Then |
|---|---|---|---|
| AC-015 | I am logged in | I open a member's profile page | I see their name, bio, follower and following counts, their posts newest first, and a follow or unfollow button (not on my own profile) |
| AC-016 | I am not logged in | I open a profile page link | I am sent to the login page and no profile data is shown |
| AC-017 | I am logged in | I look for people to follow | I can reach a list of all members, each linking to their profile |

## EPIC-003: Posts

Members publish short plain-text posts of up to 280 characters. No images, hashtags, direct messages or notifications in v1. There is no moderation or reporting in v1; members can only delete their own content.

### US-006: Create a post

**Priority:** critical

> As a member, I want to publish a short text post, so that my followers can see what I'm thinking.

| ID | Given | When | Then |
|---|---|---|---|
| AC-018 | I am logged in | I submit a post of 1 to 280 characters | it is saved with my name and timestamp and appears at the top of my profile |
| AC-019 | I am writing a post | the text is empty, only whitespace, or over 280 characters | it is not saved and I see a message explaining the limit |
| AC-020 | I am writing a post | I type text | I can see how many characters remain |
| AC-021 | a post contains markup or a link | it is displayed | it is shown as plain text only, with no images, formatting or script execution |

### US-007: Delete my own post

**Priority:** high

> As a member, I want to delete posts I wrote, so that I can remove things I no longer want shared.

| ID | Given | When | Then |
|---|---|---|---|
| AC-022 | I wrote a post | I confirm deleting it | it disappears from all feeds and profiles, along with its likes and comments |
| AC-023 | a post was written by someone else | I view it or attempt to delete it by any means | no delete option is offered and the request is refused |

## EPIC-004: Following and the home feed

Members follow and unfollow each other with immediate effect and no approval. The home feed shows posts from followed members, newest first.

### US-008: Follow and unfollow members

**Priority:** critical

> As a member, I want to follow or unfollow other members, so that I control whose posts I see.

| ID | Given | When | Then |
|---|---|---|---|
| AC-024 | I am viewing another member's profile and not following them | I choose follow | I follow them immediately without approval and the button changes to unfollow |
| AC-025 | I follow a member | I choose unfollow | I stop following them immediately and their posts leave my home feed |
| AC-026 | I am on my own profile | I look for a follow button | none is offered, and a request to follow myself is refused |
| AC-027 | I already follow a member | I follow again, such as with a double click | only one follow relationship exists |

### US-009: See a home feed of followed members' posts

**Priority:** critical

> As a member, I want a home feed of posts from people I follow, newest first, so that I can catch up quickly.

| ID | Given | When | Then |
|---|---|---|---|
| AC-028 | I follow several members who have posted | I open my home feed | I see their posts ordered from newest to oldest, each with author, time, like count and comment count |
| AC-029 | I follow nobody or those I follow have not posted | I open my home feed | I see an empty state that suggests finding members to follow |
| AC-030 | the feed has more posts than fit on one page | I reach the end of the loaded posts | I can load older posts, still in newest-first order |
| AC-031 | I have just posted | I open my home feed | my own posts are shown in the feed too |

## EPIC-005: Likes

Members can like posts. Likes are not part of comments in v1.

### US-010: Like and unlike a post

**Priority:** medium

> As a member, I want to like and unlike posts, so that I can show appreciation for what others share.

| ID | Given | When | Then |
|---|---|---|---|
| AC-032 | I see a post I have not liked | I click like | the like count increases by one and the post shows as liked by me |
| AC-033 | I have liked a post | I click like again | my like is removed and the count decreases by one |
| AC-034 | I try to like the same post more than once | requests are repeated | the post never counts more than one like from me |

## EPIC-006: Comments

Members comment on posts with plain text up to 280 characters and can delete their own comments.

### US-011: Comment on a post

**Priority:** high

> As a member, I want to write a comment on a post, so that I can join the conversation.

| ID | Given | When | Then |
|---|---|---|---|
| AC-035 | I am viewing a post | I submit a comment of 1 to 280 characters | it appears under the post with my name and timestamp, oldest first, and the comment count updates |
| AC-036 | I am writing a comment | it is empty, whitespace only or over 280 characters | it is not saved and I see a clear message |
| AC-037 | a comment contains markup | it is displayed | it is shown as plain text only |

### US-012: Delete my own comment

**Priority:** high

> As a member, I want to delete comments I wrote, so that I can retract something I said.

| ID | Given | When | Then |
|---|---|---|---|
| AC-038 | I wrote a comment | I delete it | it is removed from the post and the comment count decreases |
| AC-039 | a comment was written by someone else | I view it or try to delete it by any means | no delete option is offered and the request is refused |

## EPIC-007: Responsive layout

The phone experience is a mobile-first responsive web app. Native mobile apps are out of scope.

### US-013: Use Circle on phone and desktop

**Priority:** high

> As a member, I want all screens to work on a phone and a desktop browser, so that I can use Circle on whatever device I have.

| ID | Given | When | Then |
|---|---|---|---|
| AC-040 | a phone-width screen of 360 px | I use sign-up, login, feed, profile, posting, liking, commenting and following | every function is usable without horizontal scrolling or zooming |
| AC-041 | a desktop browser window | I use the same screens | content is laid out readably, not stretched across the full width |
| AC-042 | I use a touch device | I tap buttons and links | controls are large enough to tap reliably |

## EPIC-008: Data storage and deployment

Accounts, profiles, posts, comments, likes and follows are persisted in a PostgreSQL relational database. The product runs as a single web service that serves pages and API together, with no external paid services or API keys. Scale is a few hundred users; no further performance targets. No deadline or hard constraint has been stated.

### US-014: Persist all data reliably

**Priority:** critical

> As a member, I want my account, posts, comments, likes and follows to be saved, so that nothing is lost when the app restarts.

| ID | Given | When | Then |
|---|---|---|---|
| AC-043 | I have created content and relationships | the service is restarted | all my account, posts, comments, likes and follows are still present |
| AC-044 | a post is deleted | the data is checked | no orphaned comments or likes for that post remain |
| AC-045 | the data is inspected | I review the stored personal data | only name, email and bio are held about a person, apart from the password hash |

### US-015: Run as one service with no paid dependencies

**Priority:** high

> As a operator, I want to run Circle as a single service with a PostgreSQL database, so that hosting is simple and costs nothing extra.

| ID | Given | When | Then |
|---|---|---|---|
| AC-046 | a PostgreSQL database and configuration are provided | I start the service | it serves both the web pages and its API from that one deployment |
| AC-047 | the app is running | I review its configuration | no external paid service or third-party API key is needed |
| AC-048 | configuration needs secrets such as a database password | I read the documentation or sample configuration | secrets appear only as placeholders such as <database-password>, never real values |

## EPIC-009: Setup and usage documentation

Basic documentation for the operator and for members.

### US-016: Setup and usage guide

**Priority:** medium

> As a operator, I want a basic guide to set up, run and use Circle, so that I can get a group started without help.

| ID | Given | When | Then |
|---|---|---|---|
| AC-049 | a clean machine with the stated prerequisites | I follow the setup guide | I can configure the database, start Circle and sign up the first member |
| AC-050 | I read the guide | I look for scope information | it states the v1 limits: no email verification or emailed reset, no moderation, no images, hashtags, direct messages or notifications, and no native apps |
| AC-051 | I read the guide | I look for how members use Circle | it briefly explains posting, liking, commenting, following and deleting own content |
<!-- sdlc:auto:end epics -->
