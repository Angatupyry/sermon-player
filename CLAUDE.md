# CLAUDE.md

Rules for any AI agent working in this repository. Keep this file short; link to docs instead of copying them.

## Project

Sermon Player: a lightweight Android app for a single church to stream sermons and read their transcripts.
What it does and does not do: [docs/prd.md](docs/prd.md). Requirements have IDs (FR-10, NFR-2); cite IDs instead of repeating text.

## How we work

- Cesar is the architect and decides. Agents propose options with trade-offs; they never make product or architecture decisions on their own.
- If a task needs a decision not covered by the PRD, a spec or an ADR, stop and ask.
- Do not invent names, values, accounts or requirements. Ask.
- Everything in the repo is in English: docs, ADRs, specs, issues, PRs, commits and code. The app UI is in Spanish.
- Every change goes through a pull request. Nothing is pushed directly to `main`.
- Spec-driven flow:
  - Project level: PRD, architecture, ADRs.
  - Feature level: `specs/<feature>/spec.md` -> `plan.md` -> `tasks.md` -> GitHub issues.
  - Small changes (a bug, a UI tweak): a well-written issue is enough.
- Decisions are recorded as ADRs in `docs/adr/`. ADRs are never edited after acceptance; a new ADR supersedes an old one.
- - Branch names: `<type>/<issue-number>-<short-description>` (e.g. `docs/2-data-model`, `feat/12-login`). Types: `feat`, `fix`, `docs`, `chore`.

## Repository map

| Path | Contents |
|------|----------|
| `docs/prd.md` | Product requirements (source of truth for scope) |
| `docs/architecture.md` | Architecture and technical design |
| `docs/adr/` | Architecture Decision Records |
| `specs/<feature>/` | Spec, plan and tasks per feature |
| `specs/_template/` | Templates for new specs |
| `.github/` | Issue and PR templates |

## Working efficiently (token budget)

- Read only what the task needs. Start from the issue, its linked spec and the files it names.
- Do not read lockfiles, build output, generated code or binary assets.
- One issue per session. Before coding, give a short plan and wait for approval.
- Prefer small, focused PRs that reference the issue and the requirement IDs they implement.

## Current state

- Phase: 2 - Architecture. Data model and containers done ([docs/architecture.md](docs/architecture.md) sections 2 and 3) -> next: storage decision, auth and access design (#5).
- Backend: Supabase, Free plan ([ADR-0001](docs/adr/0001-backend.md)). File storage: not decided; Cloudflare R2 is a candidate. App stack: not decided.
- Open decisions: file storage, app stack, hosting, workflow (branches, environments, CI/CD, automated review).

Update this section at the end of each working session.
