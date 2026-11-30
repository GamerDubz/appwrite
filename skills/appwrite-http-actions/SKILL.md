---
name: appwrite-http-actions
description: Add or change Appwrite Platform HTTP endpoints correctly. Use when creating REST routes, SDK Method labels, scopes, events, audits, abuse limits, workers, or CLI tasks. Enforces Get/Create/Update/Delete/XList file names, REST verbs only, inject patterns, and sparse document updates.
---

# HTTP actions

New API endpoints live as Platform module actions under `src/Appwrite/Platform/Modules/.../Http/`, not in leftover `app/controllers/`.

## File and verb rules

Action files must be exactly: `Get.php`, `Create.php`, `Update.php`, `Delete.php`, or `XList.php` (`List` is reserved).

| REST | HTTP | File | SDK `name` |
|------|------|------|------------|
| create | POST | `Create.php` | `create` (+ qualifier if needed) |
| get | GET | `Get.php` | `get` |
| list | GET | `XList.php` | `list` |
| update | PATCH / PUT | `Update.php` | `update` |
| delete | DELETE | `Delete.php` | `delete` |

Model non-CRUD work as a **property update** (e.g. `Memberships/Status/Update.php` → `PATCH .../status`). Never RPC-style files (`Verify.php`, `Block.php`) or SDK names (`verify`, `block`, `send`).

Path, directory, class, `getName()`, and SDK `Method` `name` describe the same operation. Prefer REST-verb `getName()` for new code (legacy ids like `createTeam` exist).

## Skeleton

Canonical example: [`Teams/Http/Teams/Create.php`](../../src/Appwrite/Platform/Modules/Teams/Http/Teams/Create.php).

```php
class Create extends Action
{
    use HTTP;

    public static function getName(): string
    {
        return 'create';
    }

    public function __construct()
    {
        $this->setHttpMethod(Action::HTTP_REQUEST_METHOD_POST)
            ->setHttpPath('/v1/teams')
            ->desc('Create team')
            ->groups(['api', 'teams'])
            ->label('scope', 'teams.write')
            ->label('event', 'teams.[teamId].create')
            ->label('sdk', new Method(
                namespace: 'teams',
                group: 'teams',
                name: 'create',
                description: <<<EOT
                Create a new team...
                EOT,
                auth: [AuthType::ADMIN, AuthType::SESSION, AuthType::KEY, AuthType::JWT],
                responses: [
                    new SDKResponse(
                        code: Response::STATUS_CODE_CREATED,
                        model: Response::MODEL_TEAM,
                    ),
                ],
            ))
            ->param('teamId', '', new CustomId(), '...')
            ->inject('response')
            ->inject('dbForProject')
            ->callback($this->action(...));
    }
}
```

Write `description:` as an inline heredoc on `new Method(...)`. Do **not** point at external markdown docs for new methods. On list endpoints, do **not** add a separate `search` param — use `Query.search()` inside `queries`.

## Labels and injections

Common `label()` keys: `scope` (`{resource}.read|write`), `event`, `audits.event` / `audits.resource`, `sdk`, `resourceType`, `usage.*`, `abuse` (`Limit::attempts` / `Limit::failures`), `docs` (`false` for non-public).

Scopes are never removed from the catalog; retire with `'deprecated' => true` and keep `app/config/scopes/lock.json` in sync (`tests/unit/General/ScopesTest.php`).

Inject **object** dependencies only (`$response`, `$dbForProject`, `$user`, `$queueForEvents`, …). Never inject callables/Closures to share procedures. Register new resources in `app/init/resources.php`.

`groups()` almost always includes `api` plus the service name so matching init/shutdown hooks run.

## Document updates

Pass sparse documents with only changed attributes:

```php
$dbForProject->updateDocument('users', $user->getId(), new Document([
    'name' => $name,
]));
```

Do not set attributes on the full document and write it back unless you are in a migration or nearly every field changes.

## Workers and tasks

Also `Action` classes, without HTTP path/method.

- Workers: `desc` + `inject('message')` + objects + `callback` — see `src/Appwrite/Platform/Workers/Mails.php`.
- Tasks: CLI `param`s + `inject` + `callback` — see `src/Appwrite/Platform/Tasks/QueueRetry.php`.

## Conventions checklist

- No new `preg_*` / regex validators; use string functions or existing validators.
- Shell via `Utopia\Console\Command` + `Console::execute()`, never string `exec()`.
- Env vars: `_APP_` + `SCREAMING_SNAKE_CASE`.
- Spans in handlers: only `Span::add($key, $value)`; keys `snake_case` with dots for children (`project.id`).
- Match the nearest existing module; keep `action()` readable as a story.
