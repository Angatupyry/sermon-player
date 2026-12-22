# ADR-0001: Backend

- Status: Accepted
- Date: 2026-12-22
- Decider: Cesar

## Context

The app needs a backend for authentication, the database and the API. Requirements involved:

- FR-1 to FR-3: Google sign-in only, persistent sessions, sign-out.
- FR-21 to FR-23: only the ADMIN can create, edit and delete sermons.
- FR-19, FR-20: sermons expire after 3 months, and their favorites and playback positions are deleted with them.
- NFR-1: the app must stay light on low-end phones.
- NFR-3: monthly cost as close to zero as possible.

The backend must also fit the relational data model in [architecture section 3](../architecture.md#3-data-model).

Volume (NFR-6): about 40 sermons stored at any time. The database holds metadata and Markdown transcripts, a few MB in total. Audio streaming does not go through the backend; audio file storage is a separate decision.

Prices below were checked on 2026-12-22.

## Options considered

1. **Supabase**: managed Postgres with Google auth, an auto-generated REST API, row-level security (RLS), scheduled jobs (pg_cron) and Edge Functions.
   - Pros: exact fit with the relational model, including cascade delete (FR-20) and an expiry job that runs inside the database (FR-19). Role rules for FR-21 to FR-23 are RLS policies, with no API code to write. Lowest effort for a single maintainer. $0 on the Free plan (500 MB database, 50,000 monthly active users, 5 GB egress).
   - Cons: Free projects pause after 1 week without activity and must be restored by hand. Medium lock-in: the data is standard Postgres and portable, but auth and RLS would need rewriting to move. The Pro plan costs $25/month.
2. **Custom API on Cloudflare Workers with Neon Postgres**.
   - Pros: same Postgres schema; low lock-in, because each part is replaceable. $0 on the free plans (Workers: 100,000 requests/day; Neon: 1 GB storage, 100 CU-hours/month).
   - Cons: the most code to write and maintain: Google token checks, sessions, every endpoint, admin checks and the expiry job (Cron Triggers). Neon has a short wake-up delay after idling.
3. **Firebase (Auth and Firestore)**.
   - Pros: mature Android SDK; Firestore is free within the Spark quotas (50,000 reads/day).
   - Cons: a document database with no foreign keys or cascade, so FR-20 needs custom deletion code and the data model must be redesigned. High lock-in. Cloud Storage requires the paid Blaze plan, which needs a card. The SDK is heavier, which works against NFR-1.

## Decision

Supabase on the Free plan (option 1).

It matches the data model directly, needs the least custom code, and costs $0 at the MVP volume. If the pause after a week without activity becomes a problem in practice, the project moves to the Pro plan ($25/month).

No spike was done for this ADR. RLS rules separating read-only users from admin writes are standard and well documented, so they do not change this decision.

## Consequences

- Expected monthly cost for the MVP: $0. If the project moves to Pro: $25/month.
- Authorization lives in the database as RLS policies based on `USER.role`, not in application code.
- The expiry job (FR-19) runs as a scheduled database job. Deleting a sermon's audio file depends on the storage decision, which is still open.
- Moving away from Supabase later means rewriting auth and the RLS rules; the Postgres data and schema can be moved as they are.
- Google sign-in on a sideloaded APK is validated in #5; if it fails, this ADR may be superseded.
