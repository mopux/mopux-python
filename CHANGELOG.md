# Changelog

All notable changes to `mopux` are documented here. The project follows [Semantic Versioning](https://semver.org/).

## Unreleased

## 0.4.0 - 2026-12-29

Targets Mopux API 1.6.0.

### Added

- `tags.list(project_id=None)` lists the task tags in use (`GET /tags`) with their task count, as `Tag` models.
- `tasks.my(tags=[...])` keeps the tasks with any of the given tags (up to 20, case-insensitive).
- Webhook events `task.tagged` and `task.untagged` (`WebhookEventType.TASK_TAGGED` / `TASK_UNTAGGED`), with `event.added_tags`, `event.removed_tags` and `event.tags`.

### Changed

- Documented that read-only personal agent tokens (`mopux:read`) get `403` on any write.

## 0.3.0 - 2026-11-30

Targets Mopux API 1.5.0.

### Added

- Expose `is_delayed` on task responses and webhook task payloads.
- Accept `delayed` as a task status filter on the project board and My Tasks.

### Removed

- **Breaking:** Removed task status `-1`. Read the task's delay flag alongside its status.

- **Breaking:** Removed `tasks.assign()` (the `PATCH /tasks/{taskId}/assign` endpoint) and its `assignee_id` parameter. Use `update()` with `assignees` to add, remove, or replace task assignees.
- **Breaking:** Removed `assigned_to` from task responses and webhook task payloads, and `assigned_to` and `old_assigned_to` from project activity. Read task assignees from `assignees`.

## 0.2.0 - 2026-11-25

Targets Mopux API 1.3.0 (Mopux 1.14.0).

- Verify incoming Mopux webhooks and parse signed events with typed access to task details and event data.

## 0.1.0 - 2026-11-22

First release.

- Sync (`Mopux`) and async (`AsyncMopux`) clients for the Mopux API v1 (spec 1.2.0): all 71 operations.
- Pydantic models generated from the OpenAPI spec, tolerant of unknown and missing fields.
- `Mopux.login()`, token functions and `with_token()`.
- `Page` with lazy `iter…()` helpers; accepts Laravel pagination, page fields and the plain lists of API 1.1.
- Typed errors, including `AuthorizationError.is_plan_restriction()` / `is_billing_blocked()` and `UncertainWriteError`.
- Retries for 429 and failed reads; writes are never retried.
- `Upload` for task documents and comment attachments; `MockApi` in `mopux.testing`.
