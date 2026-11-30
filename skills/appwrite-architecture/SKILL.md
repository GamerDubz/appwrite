---
name: appwrite-architecture
description: Orient an agent in the Appwrite server monorepo. Use when exploring layout, choosing where new code belongs (src/Appwrite vs packages vs apps/console), registering modules, or explaining the PHP/Swoole hybrid stack. Covers AGENTS.md layout, Utopia vs Appwrite-domain boundaries, process entrypoints, and monorepo packages.
---

# Appwrite architecture

Self-hosted Backend-as-a-Service. Hybrid monolithic-microservice on **PHP 8.5+** and **Swoole 6**, shipped as Docker containers. Coding contract: root [`AGENTS.md`](../../AGENTS.md).

## Where code lives

| Path | Role |
|------|------|
| `src/Appwrite/` | Appwrite-specific domain libraries (one directory per problem) |
| `src/Appwrite/Platform/` | HTTP modules, workers, CLI tasks |
| `src/Appwrite/Utopia/{Lib}/` | Appwrite adapters that wrap Utopia libraries |
| `src/Executor/` | Open Runtimes executor HTTP client |
| `packages/` | Absorbed Utopia Composer packages (`bin/monorepo`) |
| `apps/` | Deployable apps with their own runtime (`apps/console`) — not PHP autoload |
| `app/` | Bootstrap, config, views, leftover controllers, process harnesses |
| `bin/` | CLI entry points (`worker-*`, `schedule-*`, `doctor`, `migrate`, …) |
| `tests/e2e/`, `tests/unit/` | Contract and library tests |

Do **not** confuse `apps/` (Console and friends) with `app/` (PHP server).

## Utopia vs Appwrite domain

- **Generic** (validators, storage, cache, queues, HTTP, databases, locks, DNS) → Utopia package under `packages/<name>` or an existing Composer Utopia dependency. Fix the library; do not paper over gaps in Appwrite.
- **Appwrite product** (events, SDK specs, GraphQL, usage, migrations, platform modules) → `src/Appwrite/{Concept}/`.
- **Wrapping a Utopia lib** → `src/Appwrite/Utopia/{Lib}/` (`Appwrite\Utopia\{Lib}`), mirroring the library name.

Never invent `Helper` / `Utils` classes. Prefer private methods on the action, a flat shared base only when siblings share a real step, then domain libraries, then document methods (e.g. `Documents/User.php`).

## Platform modules

Each module under `src/Appwrite/Platform/Modules/` owns one domain. Register new modules in `src/Appwrite/Platform/Appwrite.php`.

Typical shape:

```
Modules/Functions/
  Module.php
  Http/Functions/{Create,Get,Update,Delete,XList}.php
  Http/Deployments/...          # sibling resources, not nested under Functions/
  Workers/Builds.php
  Services/{Http,Workers}.php
```

Top-level resources in the same module are **siblings**. Nest only resource properties (e.g. `Deployments/Template/Create.php`).

## Process entrypoints

All load `app/init.php`, then init by type:

| Process | File | Type |
|---------|------|------|
| HTTP | `app/http.php` | `Service::TYPE_HTTP` |
| Worker | `app/worker.php` | `Service::TYPE_WORKER` |
| CLI | `app/cli.php` | `Service::TYPE_TASK` |

HTTP flow: `Http::init` (by `groups`) → action → `Http::shutdown`; on exception, `Http::error`. Shared API hooks (`api` group) live in `app/controllers/shared/api.php`. CORS/router in `app/controllers/general.php`.

## Stack and commands (dev)

- PostgreSQL default platform DB; Redis 7; Docker + Traefik.
- `docker compose up -d --force-recreate --build` to rebuild.
- Prefer targeted QA: `composer lint <file>`, `composer format <file>`, one e2e service or `--filter`. Full `composer analyze` is slow.

## Before writing code

1. Read [`AGENTS.md`](../../AGENTS.md) for the area you touch (HTTP actions, reuse, conventions, collections, tests).
2. Copy the nearest existing module pattern (`Teams`, `Users`, `Compute/Base.php`) — do not invent a parallel style.
3. Console UI work → `apps/console` and [`apps/console/AGENTS.md`](../../apps/console/AGENTS.md); use skill `appwrite-console`.
