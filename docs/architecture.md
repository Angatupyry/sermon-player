# Architecture

Status: Not started. Filled in during the architecture phase; each significant decision links to its ADR.

## 1. Context (C4 level 1)

The system, its users and the external services it depends on.

## 2. Containers (C4 level 2)

Mobile app, backend, database, file storage and how they communicate.

## 3. Data model

Entities, relationships and the database schema. Derived from [PRD section 6](prd.md).

## 4. Key flows

- Sign in with Google
- Browse and play a sermon (streaming, resume position)
- Admin uploads a sermon (compression, storage)
- Expiry: label in the last 15 days, deletion after 3 months

## 5. Security and access

Authentication, roles (USER, ADMIN) and data access rules.

## 6. Environments and deployment

Environments, CI/CD, APK distribution and app updates.

## 7. Observability

Logging, error tracking and monitoring.

## 8. Costs

Expected monthly cost per service.
