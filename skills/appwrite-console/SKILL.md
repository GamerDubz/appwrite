---
name: appwrite-console
description: Develop the Appwrite Console in apps/console (TanStack Start, Tailwind, ShadCN). Use when changing Console UI, routes, React Query data, Appwrite SDK usage, or pairing API changes with sdk:preview / pkg.pr.new Console SDK pins. Follow apps/console/AGENTS.md.
---

# Console (`apps/console`)

Console and UI work lives in [`apps/console`](../../apps/console). Full agent guidance: [`apps/console/AGENTS.md`](../../apps/console/AGENTS.md). Stack: **TanStack Start**, **Tailwind CSS**, **ShadCN UI**. Prefer existing stack over new libraries.

## SDK usage

- Client-side only via `src/lib/appwrite/sdk.ts`.
- Console ops: `sdk.forConsole.*` (projects, account, organizations).
- Project ops: `sdk.forProject(projectId).*` (databases/tables, functions, storage, …).
- Always type with `Models.*` from `@appwrite.io/console`. Check `node_modules/@appwrite.io/console/src/services/*.ts` for signatures — never guess.

```typescript
import { sdk } from '@/lib/appwrite/sdk'
import type { Models } from '@appwrite.io/console'

const projects = await sdk.forConsole.projects.list()
const databases = await sdk.forProject(projectId).tablesDB.list()
```

## Unreleased API + Console in the same PR

`@appwrite.io/console` tracks the Cloud spec. An endpoint added in this repo is missing until a Console SDK release. In the same PR:

1. At repo root: `docker compose build appwrite` (CLI needs the utopia-extended image).
2. In `apps/console`: `bun run sdk:preview` overlays this branch's console spec, builds the SDK, installs into `node_modules`.
3. After push, SDK Preview publishes to pkg.pr.new. Pin `@appwrite.io/console` to `https://pkg.pr.new/appwrite/appwrite/@appwrite.io/console@<sha>` (commit SHA, not the moving `@<pr>` URL). Restore pinned release once Cloud ships it. `bun install --force` restores the pinned SDK locally.

## File organization

- Route-aligned components; global under `components/global/`; pages under `components/pages/`.
- List/detail pages: always `View.tsx` exporting `View`. Detail: `$resourceId/View.tsx`.
- Dialogs: `CreateResource.tsx` / `UploadResource.tsx` (no `Dialog` suffix).
- No namespace repetition in paths or names (`/sites/create`, not `/sites/create-site`).

## React Query

- Extract async fetchers for reuse in hooks and route loaders.
- Prefetch crucial data in route loaders to avoid layout shift.
- Query keys: `['resource', 'scope', id, ...params]`.

## Boundaries

- Do not put Console UI logic into PHP modules or vice versa.
- Product API changes still follow `appwrite-http-actions` and `appwrite-testing` on the server side.
