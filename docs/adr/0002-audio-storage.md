# ADR-0002: Audio storage and streaming

- Status: Accepted
- Date: 2026-12-22
- Decider: Cesar

## Context

The app needs somewhere to store sermon audio and a way to stream it to signed-in members. Requirements involved:

- FR-7: audio is streamed, not downloaded.
- FR-19: expired sermons are deleted completely, including the audio file.
- FR-24: the admin sees a clear error if an upload fails.
- FR-25: the admin uploads audio already compressed for voice; the app validates format and maximum size.
- NFR-2: low mobile data use for listeners.
- NFR-3: monthly cost as close to zero as possible.
- NFR-6: about 40 sermons stored at any time.

The backend is Supabase on the Free plan ([ADR-0001](0001-backend.md)). Transcripts are not part of this decision: they are stored as Markdown in the sermon record ([architecture section 3.5](../architecture.md#35-choices-made)).

Assumptions for the estimates below:

- A sermon lasts about 1 hour.
- Audio is about 30 MB per hour; the admin can compress to about 16 MB per hour. Estimates use 30 MB per hour.
- About 50 active listeners, each listening to both weekly sermons (about 400 full listens per month).

Prices were checked on 2026-12-22.

## Options considered

1. **Supabase Storage**, in the same project as the backend.
   - Pros: one vendor and one SDK. Access rules are RLS policies on storage objects, with no extra code. Signed URLs are built in.
   - Cons: the Free plan includes 1 GB of storage and 5 GB cached plus 5 GB uncached egress per month. 400 listens × 30 MB ≈ 12 GB per month, which exceeds the free egress and would force the Pro plan ($25/month). Storage is tied to Supabase.
2. **Cloudflare R2**, a private bucket accessed through signed URLs issued by Supabase Edge Functions.
   - Pros: no egress charges, so streaming cost does not grow with listeners. The free tier (10 GB storage, 10 million reads and 1 million writes per month) covers the MVP volume. Standard S3 API, so low lock-in.
   - Cons: a second account to manage. R2 credentials live as Edge Function secrets. Two or three small Edge Functions must be written and maintained (issue read URL, issue upload URL, delete).

For compression, the options were encoding on the admin's phone (AAC or Opus) or on a server. Both were dropped: the admin already compresses audio with an external app before uploading.

## Decision

Cloudflare R2 (option 2), with no audio processing in the app or on a server.

**Storage and access**

- Audio files are kept in a private R2 bucket. `SERMON.audio_ref` holds the object key.
- Reading: an Edge Function checks that the user is signed in and returns a signed read URL that expires after **2 hours**. The app streams directly from R2 using that URL (FR-7) and requests a new URL each time playback starts.
- Uploading: an Edge Function checks that the user is an ADMIN and that the declared file size is within the maximum. It returns a signed upload URL that includes the declared size, so R2 rejects a file larger than declared.
- Deleting: the expiry job (FR-19) and manual deletion (FR-23) call an Edge Function that deletes the file in R2 and then the sermon row. Favorites and playback positions are deleted by cascade (FR-20).

**Upload validation (FR-25)**

- Accepted formats: MP3 and M4A/AAC. Both play natively on all Android versions the app is likely to support. OGG/Opus is not accepted, because Android only plays it natively from Android 10.
- Maximum file size: a server-side setting, **initially 80 MB**. That is about 2.5 hours at 30 MB per hour. The upload Edge Function enforces it. The app reads the current value from the server and checks the file before uploading, so the limit can be changed without an app update or a new ADR.
- The app checks that the file can be read and takes `duration_seconds` from its metadata. A file that fails any check is rejected with a clear error (FR-24).

## Cost estimate (3 months of sermons, NFR-6)

| Item | Volume | R2 free tier | Cost |
|------|--------|--------------|------|
| Storage | ~40 sermons × 30 MB ≈ 1.2 GB | 10 GB-month | $0 |
| Streaming | ~400 listens × 30 MB ≈ 12 GB/month | Egress is not charged | $0 |
| Reads | Tens of requests per listen; under 100,000/month | 10 million/month | $0 |
| Uploads and deletes | About 10 per month | 1 million/month; deletes are free | $0 |

Expected monthly cost: **$0**. At 16 MB per hour, storage and streaming roughly halve. Storage would only exceed the free tier at about 8 times the expected volume.

## Consequences

- Streaming cost stays at $0 regardless of the number of listeners, and the backend stays on the Supabase Free plan.
- There is a second vendor account (Cloudflare), and its R2 credentials are stored as Edge Function secrets.
- Supabase Edge Functions are part of the backend: they issue read URLs, issue upload URLs and delete files.
- The app does not encode audio. Audio quality and size depend on the admin compressing files before uploading; the size limit is the only guard.
- A signed read URL stops working 2 hours after it was issued. If a member pauses for more than 2 hours, or a sermon is longer than 2 hours, the next request to that URL fails.
- **Requirement for the player spec:** when a request to an expired signed URL fails, the app silently requests a new URL and resumes playback from the saved position (FR-10). This case must be covered by a test.
