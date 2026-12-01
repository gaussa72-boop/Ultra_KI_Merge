# Ultima Data Central

Status: architecture prepared; no production database created and no existing data moved.

Proposed repository: `Ultima-Data-Central`.

## Purpose
Protected central service for user profiles, account status, registrations and aggregate statistics, not a public user-data directory.

## Data domains
- Identity reference: internal UUID, verified email reference, display name, creation time.
- Account state: active, pending verification, suspended, closed, with reason and actor.
- Registrations: service, consent version, timestamp and verification state.
- Aggregate usage statistics with data minimization.
- Service registry: owner, data classification, retention and integration status.

## Architecture proposal
Versioned REST API; PostgreSQL with tenant isolation and row-level security; OAuth/OIDC or signed service credentials; least-privilege scopes; admin MFA; append-only audit events; TLS and encryption at rest; encrypted backups and restore drills; redacted structured logs.

## API proposal
- `GET /v1/me`
- `GET /v1/admin/users` (admin only, paginated)
- `PATCH /v1/admin/users/{id}/status` (admin scope, reason, audit)
- `POST /v1/registrations`
- `GET /v1/admin/registrations` (admin only)
- `GET /v1/admin/statistics` (aggregates only)
- `GET /health`, `GET /ready`

## Safety and privacy
No plaintext passwords; use an identity provider or Argon2id. No public all-user listing. Test cross-tenant denial. Define GDPR lawful basis, purpose, access/correction/export/deletion and retention. Never commit production records or credentials. Existing databases must first be inventoried read-only, backed up and restore-tested. No migration or destructive change without explicit approval.

## Rollout
Read-only inventory → canonical identity/data ownership → synthetic staging database → auth/audit/migrations → tenant-isolation and restore tests → privacy/security review → one-by-one integration with approval.
