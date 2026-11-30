---
name: appwrite-testing
description: Write and run Appwrite tests the way CI expects. Use when adding e2e or unit coverage, choosing CustomClient vs CustomServer vs Console suites, mapping paths in .github/ci/e2e.json, or deciding what not to unit-test (HTTP actions, workers, tasks).
---

# Testing

## What each tier covers

**E2E** (`tests/e2e/Services/{Service}/`) is the contract for the HTTP/API surface. Cover every route for success and failure through the real API: status codes, headers, cookies, response shape, SDK-visible contracts, validation, auth, scopes, permissions, project mode, and client vs server vs console sides. Also cover persistence, queue-visible behavior, workers/CLI integration, and cross-subsystem workflows users can observe.

**Unit** (`tests/unit/`) covers local `src/Appwrite/` libraries (Auth, Network, validators, mappers, parsers, filters) and config contract locks (e.g. `tests/unit/General/ScopesTest.php` ↔ `app/config/scopes/lock.json`). Path mirrors source; class `{ClassUnderTest}Test`.

### Do not unit-test

HTTP route actions (`Platform/Modules/**/Http`), CLI tasks, or workers — e2e covers those. If e2e finds a library bug and no unit test fails, add a unit regression on that library.

## E2E layout

- Shared logic in `{Service}Base` traits.
- Suites: `{Feature}{ConsoleClientTest|CustomClientTest|CustomServerTest}`.
- Traits: `Scope`, `ProjectCustom`, `SideClient`, `SideServer`, `ProjectConsole`.
- Client: `Tests\E2E\Client`.
- Methods: `test{Verb}` or `test{Verb}{Qualifier}` (e.g. `testCreateTeam`, not `testCreateTeamsTeam`).
- Group assertions under `Test for SUCCESS` / `Test for FAILURE` blocks.
- Unique IDs, emails, and names so parallel runs do not collide.

Structure: Arrange → Act → Assert. Assert observable behavior (status, body fields, error type, permission outcome, persisted value), not private call order. Prefer sparse checks over full-document equality. Avoid sleeps; use existing polling helpers. Never use reflection for private members. Never call production third-party services. Do not run Swoole coroutine work in the shared unit process.

## CI map

CI runs only the e2e lanes a change can affect, using [`.github/ci/e2e.json`](../../.github/ci/e2e.json). When you add a new e2e service, list the module and controller paths it covers. Files the map does not claim run every lane.

## Commands

```bash
# One service
docker compose exec appwrite test tests/e2e/Services/Teams

# One method
docker compose exec appwrite test tests/e2e/Services/Teams --filter=testCreateTeam

# Unit
docker compose exec appwrite test tests/unit/

# Format / lint touched PHP
composer format path/to/File.php
composer lint path/to/File.php
```

Prefer the narrowest command that validates the change before broadening.

## Scopes lock

Never remove a published scope. Mark `'deprecated' => true` instead. New scopes must be added to `app/config/scopes/lock.json` or `ScopesTest` fails.
