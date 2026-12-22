# Product Requirements Document — Sermon Player (MVP)

Status: Approved for MVP · Owner: Cesar · Last updated: 2026-12-22

## 1. Summary

A lightweight Android app for a single church. An admin uploads the sermons preached at church (Saturday and Sunday services) plus selected older sermons. Members sign in with Google, browse sermons by year, listen by streaming, and read the transcript when one is available.

## 2. Goals

- Members can listen to recent church sermons from their phones.
- The admin can publish a sermon from his phone in a few minutes.
- The app runs smoothly on old, low-end Android phones and uses little mobile data.
- Storage costs stay low by keeping each sermon available for a limited time.

## 3. Non-goals (MVP)

- iOS app.
- Publishing to the Google Play Store (the APK is distributed manually).
- Offline downloads (streaming only).
- Full-text search inside transcripts.
- Transcript highlighting synced with the audio.
- Push notifications.
- Multiple churches (multi-tenant) or multiple languages.
- A "next" button, queues or playlists.
- Bulk-upload script for older sermons.
- Keeping deleted sermons as history.
- User approval / restricted access.

## 4. Users and roles

| Role | Who | Can do |
|------|-----|--------|
| USER | Any person with a Google account | Browse, search, listen, read transcripts, favorites, resume playback |
| ADMIN | Cesar (single admin) | Everything a USER can, plus create, edit and delete sermons |

Access is open to anyone who signs in with Google. Each user record keeps a status field so approval can be added later without a migration of the model.

## 5. Functional requirements

### 5.1 Authentication
- FR-1: Users sign in with Google only.
- FR-2: The session persists across app restarts.
- FR-3: Users can sign out.

### 5.2 Browse and search
- FR-4: The home screen lists available sermons grouped by year, newest first.
- FR-5: Each list item shows title, preacher, date, part number (if any) and duration.
- FR-6: Users can search sermons by title and preacher (simple text match, no transcript search).

### 5.3 Playback
- FR-7: Audio is streamed, not downloaded.
- FR-8: Player controls: play/pause only. There is no "next"; to listen to another sermon, the user goes back to the list.
- FR-9: Playback continues in the background and with the screen locked.
- FR-10: The app saves each user's playback position per sermon and resumes from it.
- FR-11: A "Continue listening" entry shows sermons the user started but did not finish.

### 5.4 Transcript
- FR-12: If a sermon has a transcript, the user can open it and read it while (or without) listening.
- FR-13: Transcripts are stored as Markdown (exported from Google Docs), preserving paragraphs.
- FR-14: If there is no transcript, only the audio is offered.

### 5.5 Favorites
- FR-15: Users can add and remove sermons from favorites.
- FR-16: Users can see their list of favorites.

### 5.6 Availability and deletion
- FR-17: Each sermon is available for a fixed period of 3 months from its publication date (not configurable per sermon in the MVP).
- FR-18: During the last 15 days, the sermon shows a red label below it: "Esta predicación se eliminará pronto".
- FR-19: When the 3 months end, the sermon is deleted completely and automatically: audio, transcript and metadata.
- FR-20: Users' favorites and playback positions for that sermon are deleted with it.

### 5.7 Administration (in-app, ADMIN only)
- FR-21: The admin can create a sermon from his phone: audio file, title, preacher, date, part number (optional), transcript (optional).
- FR-22: The admin can edit a sermon's metadata and replace or add its transcript.
- FR-23: The admin can delete a sermon manually.
- FR-24: The admin sees upload progress and a clear error if the upload fails.
- FR-25: The admin uploads audio already compressed for voice; the app validates format and maximum size.
- FR-26: Older sermons (about 10 at the start, then a few per month) are uploaded manually through the same admin flow.

## 6. Data (per sermon)

| Field | Required | Notes |
|-------|----------|-------|
| Title | Yes | Parts of a series share the same title and differ only by part number |
| Preacher | Yes | |
| Date | Yes | Date preached; no Saturday/Sunday field |
| Part number | No | e.g. part 1, part 2 |
| Audio | Yes | Compressed for voice |
| Duration | Yes | Shown in the list (FR-5); used to mark a sermon as finished (FR-11) |
| Transcript | No | Markdown |
| Published at | Yes | Starts the 3-month window |
| Expires at | Yes | Published at + 3 months |

## 7. Non-functional requirements

- NFR-1 Performance: smooth on old, low-end Android phones; small APK; no heavy animations.
- NFR-2 Data usage: compressed audio to reduce mobile data for listeners.
- NFR-3 Cost: monthly hosting cost as close to zero as possible.
- NFR-4 Distribution: Android APK installed manually; app updates should reach users without reinstalling when possible.
- NFR-5 Language: the app UI is in Spanish; code, docs and repository content are in English.
- NFR-6 Volume: about 2 new sermons per week (≈15–50 MB each before compression), about 10 older sermons at the start, then a few older sermons per month. With the 3-month window, only about 3 months of sermons are stored at any time.

## 8. Open questions

None at the moment.
