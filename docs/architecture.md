# Architecture

Status: In progress (sections 2 and 3 done). Filled in during the architecture phase; each significant decision links to its ADR.

## 1. Context (C4 level 1)

The system, its users and the external services it depends on.

## 2. Containers (C4 level 2)

Backend: Supabase ([ADR-0001](adr/0001-backend.md)). Audio storage: Cloudflare R2 ([ADR-0002](adr/0002-audio-storage.md)).

```mermaid
flowchart LR
    user["Member or admin<br/>(Android phone)"]
    app["Android app<br/>(sideloaded APK)"]
    google["Google sign-in"]
    subgraph supabase["Supabase"]
        auth["Auth"]
        api["REST API<br/>(auto-generated)"]
        db[("Postgres<br/>RLS policies, pg_cron")]
        fn["Edge Functions<br/>(signed URLs, file deletion)"]
    end
    storage[("Cloudflare R2<br/>(private bucket)")]

    user --> app
    app -->|"sign in"| google
    app -->|"Google token, session"| auth
    app -->|"HTTPS + JWT"| api
    api --> db
    auth --> db
    app -->|"request signed URL"| fn
    db -->|"expiry job"| fn
    fn -->|"sign, delete"| storage
    app -->|"upload (admin), stream audio<br/>via signed URL"| storage
```

| Container | Responsibility | Notes |
|-----------|----------------|-------|
| Android app | UI (Spanish), playback, transcript view, admin flow, audio format and size validation before upload (FR-25) | Stack not decided yet. Does not encode audio |
| Supabase Auth | Google sign-in (FR-1), session tokens (FR-2, FR-3) | Sign-in on a sideloaded APK is validated in #5 |
| Supabase REST API | Read and write the data model; generated from the Postgres schema | No custom API code |
| Supabase Edge Functions | Issue signed read URLs (signed-in users) and upload URLs (ADMIN only, size checked); delete audio files on expiry or manual deletion | Hold the R2 credentials as secrets |
| Postgres | Data model ([section 3](#3-data-model)); RLS policies for USER and ADMIN access (FR-21 to FR-23); pg_cron job for expiry (FR-19, FR-20) | Free plan; see ADR-0001 for limits and cost |
| Cloudflare R2 | Audio files (MP3, M4A/AAC), referenced by `SERMON.audio_ref` | Private bucket; signed read URLs expire after 2 hours. See ADR-0002 |

- Audio is streamed from R2 directly to the app; it does not pass through the API.
- The expiry job calls an Edge Function that deletes the audio file in R2, then the sermon row.

## 3. Data model

Technology-agnostic model for the MVP. Derived from [PRD section 6](prd.md#6-data-per-sermon). The concrete schema (column types, indexes, storage engine) follows the backend ADR.

### 3.1 Entity-relationship diagram

```mermaid
erDiagram
    USER ||--o{ FAVORITE : "marks"
    USER ||--o{ PLAYBACK_PROGRESS : "has"
    SERMON ||--o{ FAVORITE : "is marked in (cascade delete)"
    SERMON ||--o{ PLAYBACK_PROGRESS : "is tracked in (cascade delete)"

    USER {
        id id PK
        string google_id UK
        string email
        string display_name
        enum role "USER | ADMIN"
        enum status "ACTIVE"
        timestamp created_at
    }
    SERMON {
        id id PK
        string title
        string preacher
        date preached_on
        int part_number "optional"
        string audio_ref
        int duration_seconds
        text transcript_md "optional"
        timestamp published_at
        timestamp expires_at
    }
    FAVORITE {
        id user_id PK, FK
        id sermon_id PK, FK
        timestamp created_at
    }
    PLAYBACK_PROGRESS {
        id user_id PK, FK
        id sermon_id PK, FK
        int position_seconds
        boolean finished
        timestamp updated_at
    }
```

### 3.2 Entities

**USER**: a person who signed in with Google.

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| id | identifier | Yes | Surrogate primary key |
| google_id | string | Yes | Google account subject; unique |
| email | string | Yes | From the Google account |
| display_name | string | Yes | From the Google account |
| role | enum `USER`, `ADMIN` | Yes | Default `USER`; one admin in the MVP |
| status | enum `ACTIVE` | Yes | Default `ACTIVE`; more values (e.g. for approval) are a future ADR |
| created_at | timestamp | Yes | |

**SERMON**: one recorded sermon.

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| id | identifier | Yes | Surrogate primary key |
| title | string | Yes | Parts of a series share the same title |
| preacher | string | Yes | |
| preached_on | date | Yes | Date preached (PRD "Date") |
| part_number | positive integer | No | Set only for sermons that belong to a series |
| audio_ref | string | Yes | Reference (key or URL) to the compressed audio file in file storage |
| duration_seconds | integer | Yes | Shown in the list (FR-5); used for "finished" (FR-11) |
| transcript_md | text | No | Markdown, stored in the sermon record |
| published_at | timestamp | Yes | Starts the availability window |
| expires_at | timestamp | Yes | `published_at` + 3 months; stored, not computed at query time |

**FAVORITE**: a user's favorite sermon. Primary key `(user_id, sermon_id)`.

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| user_id | identifier | Yes | References USER |
| sermon_id | identifier | Yes | References SERMON; cascade delete |
| created_at | timestamp | Yes | Orders the favorites list |

**PLAYBACK_PROGRESS**: where a user is in a sermon. Primary key `(user_id, sermon_id)`; one row per user and sermon.

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| user_id | identifier | Yes | References USER |
| sermon_id | identifier | Yes | References SERMON; cascade delete |
| position_seconds | integer | Yes | Resume point (FR-10) |
| finished | boolean | Yes | Set by the app when playback reaches the end |
| updated_at | timestamp | Yes | Orders "Continue listening" |

### 3.3 Expiry and deletion

- A sermon is deleted when `expires_at` has passed (FR-19), or manually by the admin (FR-23).
- FAVORITE and PLAYBACK_PROGRESS reference SERMON with cascade delete, so deleting a sermon removes its favorites and playback positions (FR-20).
- The transcript is part of the sermon record and is deleted with it.
- The audio file lives in file storage and is not covered by a database cascade. The process that deletes a sermon must also delete the file at `audio_ref`. How this is done depends on the backend decision.
- The "deleted soon" label (FR-18) is shown when `now >= expires_at - 15 days`; it needs no extra field.

### 3.4 Requirement mapping

| Requirement | Model |
|-------------|-------|
| PRD 4 (roles, status) | `USER.role`, `USER.status` |
| PRD 6 Title, Preacher, Date, Part number | `SERMON.title`, `preacher`, `preached_on`, `part_number` |
| PRD 6 Audio, Duration, Transcript | `SERMON.audio_ref`, `duration_seconds`, `transcript_md` |
| PRD 6 Published at, Expires at | `SERMON.published_at`, `expires_at` |
| FR-1 | `USER.google_id` |
| FR-4 | `SERMON.preached_on` (group by year, newest first) |
| FR-5 | `SERMON.title`, `preacher`, `preached_on`, `part_number`, `duration_seconds` |
| FR-6 | `SERMON.title`, `preacher` |
| FR-10 | `PLAYBACK_PROGRESS.position_seconds` |
| FR-11 | `PLAYBACK_PROGRESS` where `position_seconds > 0` and `finished = false` |
| FR-13, FR-14 | `SERMON.transcript_md` (null means no transcript) |
| FR-15, FR-16 | `FAVORITE` |
| FR-17, FR-18 | `SERMON.published_at`, `expires_at` |
| FR-19, FR-20, FR-23 | Cascade delete from SERMON; audio file deleted by the same process |
| FR-21, FR-22 | `SERMON` fields |

### 3.5 Choices made

| Choice | Options considered | Picked by Cesar |
|--------|--------------------|-----------------|
| Series | Separate SERIES entity; `series_name` on SERMON; no series concept | No series concept: parts share a title and differ by `part_number`. Grouping parts is out of scope for the MVP |
| Title | Optional; required | Required |
| Roles and status | Columns on USER; separate ROLE table | Columns on USER; `status` has only `ACTIVE` for now |
| Transcript storage | Markdown text in the sermon record; file in file storage | Text in the sermon record |
| "Finished" (FR-11) | Explicit `finished` flag; derived from position vs. duration | Explicit flag |
| `expires_at` | Stored; computed from `published_at` | Stored |
| Primary keys | Surrogate ids on USER and SERMON; composite keys on FAVORITE and PLAYBACK_PROGRESS | As listed |
| Duration | Not stored; `duration_seconds` on SERMON | Stored (added to PRD section 6) |

### 3.6 Notes for later specs

- Admin spec: the title field suggests existing titles (autocomplete) so that parts of a series use the same title.

## 4. Key flows

- Sign in with Google
- Browse and play a sermon (streaming, resume position)
- Admin uploads a sermon (validation, storage)
- Expiry: label in the last 15 days, deletion after 3 months

## 5. Security and access

Authentication, roles (USER, ADMIN) and data access rules.

## 6. Environments and deployment

Environments, CI/CD, APK distribution and app updates.

## 7. Observability

Logging, error tracking and monitoring.

## 8. Costs

Expected monthly cost per service.
