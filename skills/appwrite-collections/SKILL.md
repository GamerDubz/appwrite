---
name: appwrite-collections
description: Safely add or change Appwrite project collections. Use when editing app/config/collections, writing patch/migrate scripts that createCollection, or reasoning about shared-tables tenants and Deletes::cleanDatabaseCollections. Prevents wiping shared metadata on project delete.
---

# Project collections

Source of truth for which collections a project owns:

[`app/config/collections/projects.php`](../../app/config/collections/projects.php)

(merged with `common.php` into `Config::getParam('collections')['projects']`).

## Delete behavior (shared tables)

When a project is deleted, [`Deletes::cleanDatabaseCollections()`](../../src/Appwrite/Platform/Workers/Deletes.php) walks every collection in `_metadata`:

- Collection **in** the config → only that tenant's rows are removed.
- Collection **not** in the config → `deleteCollection()` drops the shared table and its global (`_tenant` null) metadata for **every** project on the host.

If a collection exists on a shared-tables host before it is listed in the config, the next project deletion can wipe it for all tenants. This happened to `analyticsProperties` in production.

## Adding a collection (order matters)

1. **First** add the collection to `app/config/collections/projects.php`, merge, and deploy that change.
2. **Only then** run the patch/migrate script that creates the collection.

Never hardcode a collection schema only inside a patch script.

## Shared-tables create

On a shared-tables host, create the collection as a **global shared collection**:

```php
$dbForProject->setTenant(null);
$dbForProject->createCollection(/* ... */);
```

If `createCollection()` runs while a project's tenant is set, `_metadata` gets that tenant and the collection is missing for every other project on the host.

## Naming

- Collections: lowercase plural.
- Attributes: camelCase; do not prefix with the collection name.
- `resourceType` is usually plural (`functions`, `sites`, `deployments`).

## Sparse updates

When updating documents in application code, pass only changed attributes (see skill `appwrite-http-actions`). Exceptions: migrations, `array_merge()` with `getArrayCopy()`, updates where nearly all attributes change, complex nested relationship logic.
