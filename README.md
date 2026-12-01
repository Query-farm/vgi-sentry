<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Sentry Issues, Events, Discover, Releases and Crons in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-sentry/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-sentry/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-sentry/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-sentry?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/sentry/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-sentry</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

[Sentry](https://sentry.io) error and performance monitoring as SQL, read-only, through the
[Sentry REST API](https://docs.sentry.io/api/) — sentry.io (US or EU data residency) or a
self-hosted Sentry. Triage issues with SQL filters that become Sentry issue search, look
inside their events and tag distributions, run Discover queries over errors, transactions
and spans, see what shipped and whether it is stable, audit alerting and cron jobs, and
watch how much volume is accepted or dropped.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/sentry/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'sentry' AS sentry (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-sentry'
);

-- The issues() result columns (binds only; create a sentry secret and drop
-- LIMIT 0 for rows)
SELECT short_id, title, status, level, event_count, last_seen
FROM sentry.main.issues()
LIMIT 0;

-- discover() names its columns after the fields (binds only; needs a sentry
-- secret for rows)
SELECT transaction, count, p95_transaction_duration
FROM sentry.main.discover(
  'transactions',
  ['transaction', 'count()', 'p95(transaction.duration)']
)
LIMIT 0;

-- Every organization
SELECT slug, name, region_url FROM sentry.main.organizations ORDER BY slug;
```

## Documentation

- **[Orchard: Query Sentry Issues, Events, Discover, Releases and Crons](https://query.farm/products/orchard/connectors/sentry/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/sentry/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (search quoting, Link paging, backoff, discover naming)
make test-sql                  # test/sql/sentry.test through Haybarn 2.0 (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
