# Data Model

<!-- sdlc:auto:start entities -->
### users

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| name | varchar(50) | False | — | False |
| email | citext | False | — | False |
| bio | varchar(160) | False | — | True |
| password_hash | varchar(255) | False | — | False |
| created_at | timestamptz | False | — | False |

### sessions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| token | varchar(255) | True | — | False |
| user_id | uuid | False | users.id | False |
| created_at | timestamptz | False | — | False |
| last_activity_at | timestamptz | False | — | False |

### posts

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| author_id | uuid | False | users.id | False |
| content | varchar(280) | False | — | False |
| created_at | timestamptz | False | — | False |

### comments

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| post_id | uuid | False | posts.id | False |
| author_id | uuid | False | users.id | False |
| content | varchar(280) | False | — | False |
| created_at | timestamptz | False | — | False |

### likes

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| post_id | uuid | True | posts.id | False |
| user_id | uuid | True | users.id | False |
| created_at | timestamptz | False | — | False |

### follows

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| follower_id | uuid | True | users.id | False |
| followee_id | uuid | True | users.id | False |
| created_at | timestamptz | False | — | False |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
| Source | Target | Type |
|---|---|---|
| users | sessions | one-to-many |
| users | posts | one-to-many |
| posts | comments | one-to-many |
| users | comments | one-to-many |
| posts | likes | one-to-many |
| users | likes | one-to-many |
| users | follows | one-to-many |
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  users {
    uuid id PK
    varchar_50_ name
    citext email
    varchar_160_ bio
    varchar_255_ password_hash
    timestamptz created_at
  }
  sessions {
    varchar_255_ token PK
    uuid user_id FK
    timestamptz created_at
    timestamptz last_activity_at
  }
  posts {
    uuid id PK
    uuid author_id FK
    varchar_280_ content
    timestamptz created_at
  }
  comments {
    uuid id PK
    uuid post_id FK
    uuid author_id FK
    varchar_280_ content
    timestamptz created_at
  }
  likes {
    uuid post_id PK,FK
    uuid user_id PK,FK
    timestamptz created_at
  }
  follows {
    uuid follower_id PK,FK
    uuid followee_id PK,FK
    timestamptz created_at
  }
  users ||--o{ sessions : "one-to-many"
  users ||--o{ posts : "one-to-many"
  posts ||--o{ comments : "one-to-many"
  users ||--o{ comments : "one-to-many"
  posts ||--o{ likes : "one-to-many"
  users ||--o{ likes : "one-to-many"
  users ||--o{ follows : "one-to-many"
```
<!-- sdlc:auto:end er-diagram -->
