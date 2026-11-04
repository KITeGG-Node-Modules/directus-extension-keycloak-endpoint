# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Files (`directus_files`) join the deletion scope: requested with a transfer
  recipient they are transferred to it (`uploaded_by`); otherwise they are
  deleted from the database and the file storage. Files have no co-author
  concept, so "not selected" always means deleted. The attribution-clearing
  pass remains as a safety net for leftovers (files the user only modified,
  or failed transfers) so the account deletion cannot fail on the
  `directus_files_uploaded_by` foreign key.
- `deploy/pvc-delete-rbac.yaml`: Role/RoleBinding manifest granting the
  Directus service account the Kubernetes permissions to delete JupyterHub
  home volumes (see README for the placeholders).

### Changed

- Pin `kitegg-directus-extension-common` to v1.1.0 (release 466a81b,
  previously an unpinned `main` ref): working Keycloak token cache with
  single-flight and timeouts, the self-service whitelist enforced on the
  request body, 502 responses for upstream failures instead of misleading
  403s, masked upstream error bodies, and a `client_credentials`
  service-account grant by default (the legacy password grant remains as a
  fallback).

### Fixed

- Deletion tolerates stale Keycloak links: users whose Keycloak account no
  longer exists (and Directus-only users without `external_identifier`) can
  be deleted and edited — the permission checks no longer fail while reading
  the missing account's groups, and `GET /keycloak/users/<ID>` falls back to
  Directus data flagged `keycloakMissing`.
- The deletion rank check resolves role names through the users relation
  (`role.name`) — direct `directus_roles` reads kept failing under the
  caller's permission snapshot — and detects the admin caller via
  accountability instead of a permitted field read.
- `gpu_reservations` scope filtering resolves the user through its junction
  table; the previous plain equality failed on the m2m ("invalid input
  syntax for type integer: NaN").
- Objects without co-authors and outside the transfer scope are deleted
  instead of left behind; the fallback recipient becomes author of
  transferred objects via the junction, and every known junction table is
  pruned so nothing references the deleted account.
- JupyterHub step: the API base URL is normalized when `/hub/api` is missing
  (403 `'_xsrf' argument missing` on DELETE), the user is probed before the
  server stop (500 `AttributeError` on unknown users), partial progress is
  preserved in the step report on errors, and step errors carry the
  backend's response detail instead of generic axios messages. Kubernetes
  (PVC deletion) errors are enriched the same way.

## [1.0.0] - 2026-10-26

Initial documented release.

### Added

- User administration endpoint `/keycloak/users`, restricted to Directus
  `admin` users or Keycloak `management` group members:
  - Find users (`GET /keycloak/users`) with Keycloak query params
  - Get a single user (`GET /keycloak/users/<ID>`)
  - Create a user (`POST /keycloak/users`) with a one-time password and an
    optionally linked Directus user (`skipDirectusUser`)
  - Update a user (`PATCH /keycloak/users/<ID>`)
  - Reset a password (`POST /keycloak/users/<ID>/password`)
- Cross-system user deletion (`DELETE /keycloak/users/<ID>`) in dependency
  order — JupyterHub (server stop, hub user, home volume), Directus (object
  transfer/undeploy, junction cleanup), Keycloak — with an idempotent,
  per-step report for safe retries.
- Role ranking enforcement for deletion (staff < management < admin).
- `lastLogin` (via a Keycloak last-login event listener) and `lastSeen`
  (Directus `last_access`) in user results.
- Group value endpoints: `GET /keycloak/associations`,
  `GET /keycloak/types`, `GET /keycloak/profiles`.

[Unreleased]: https://github.com/KITeGG-Node-Modules/directus-extension-keycloak-endpoint/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/KITeGG-Node-Modules/directus-extension-keycloak-endpoint/releases/tag/v1.0.0
