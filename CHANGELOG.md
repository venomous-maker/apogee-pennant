# Changelog

Every release of apogee-pennant, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.3.2 (2026-12-29)

- Uses the release of apogee-package made for grav 1.25.0 (it pinned the one before).

## 0.3.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.3.0 (2026-12-29)

Needs grav 1.24.0 or later.

- `values`, `allAreActive`, `someAreActive` and `allAreInactive` take the features written
  out: `allAreActive("search", "checkout")`. An array still works.
- **Fixed: `CacheFeatureStore` kept its lock when the cache failed** (Redis away for a
  moment), and every later change of a feature waited for ever.

## 0.2.4 (2026-12-15)

- Dependencies moved to their new releases: apogee-package 0.1.4.

## 0.2.3 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-container 0.2.1, apogee-package 0.1.3, apogee-config 0.2.1, apogee-routing 0.3.1, grav-orbit 0.3.2, apogee-http 0.3.1, grav-cache 0.2.5.

## 0.2.2 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of apogee-package, grav-cache.

## 0.2.1 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of apogee-package, grav-cache, grav-db, grav-orbit.

## 0.2.0 (2026-11-25)

Needs grav 1.12.0 or newer.

- Values kept a moment in a sharded, bounded LruCache (no lock shared by every
  check); needs grav 1.13.0 or newer.
- `PennantPackage`: the module connects itself to an apogee-framework app (apogee-package):
  its settings, wiring moved here from the framework.
- Its tables as a migration (`CreateFeaturesTable`, run by `migrate`); the store's own
  table-making method uses the same definition.

### Dependencies

- Uses apogee-package 0.1.0, apogee-routing 0.3.0, grav-orbit 0.3.0, apogee-http 0.3.0, grav-cache 0.2.2 (from their GitHub tags).

## 0.1.1 (2026-11-21)

- Values read or resolved are kept in the process for `cacheMs` (1 s by
  default): a repeated check asks the store nothing (about 50 times faster on
  SQLite, more over a network). Changes made through Pennant show at once;
  `Feature.flushCache()`.

## 0.1.0 (2026-11-21)

The first release. Needs grav 1.10.1 or newer.

- `Feature` and `Features`: resolvers decided once per scope and stored, rich
  values, activating and deactivating for a scope or everyone, forgetting and
  purging.
- `Rollout.percent` and `Rollout.pick`: stable percentage rollouts and variants.
- Memory, database (grav-db) and cache (grav-cache) stores.
- `EnsureFeature` route middleware.
