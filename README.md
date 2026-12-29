# Scrapy Cookbook — collect, validate, deduplicate, and export permitted web data

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## Purpose and scope

A **Scrapy cookbook** for polite web scraping spiders, validation pipelines, and exports. The first example uses Scrapy 2.19.0 and Python 3.11+ against the educational Books to Scrape target. Scrape only sources you are allowed to scrape, and respect robots.txt. It is intended for data engineers who collect public web data into structured datasets. Validate each pattern against your own data, software versions, and operating environment before adopting it.

## Status

**Status:** Active, public — bounded spider, provenance enrichment, validation/deduplication pipelines, optional SQLite persistence, optional JSON crawl summary, optional idempotent SQLite-backed JSONL export, and PostgreSQL export patterns implemented. CI runs offline unit tests, fake-connection PostgreSQL pipeline tests, PostgreSQL 15 service-container integration tests, and a disposable-database backup/restore smoke test. Live target compatibility, long-running crawl behavior, off-host backup recovery, and downstream production ingestion remain unverified.

**What this repository is:** Scrapy patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Who this is for

Data engineers who collect public web data into structured datasets.

## Prerequisites

- Python 3.11+
- Scrapy 2.19.0 (pinned in the first example)
- A robots-respecting demo target for the first spider

## Quickstart

Requires Python 3.11 or newer. Install the pinned Scrapy dependency and run the bounded educational spider from the repository root:

```bash
python -m pip install -r examples/01-first-spider/requirements.txt
scrapy runspider examples/01-first-spider/spider.py -O products.json
python -m unittest discover -s examples/01-first-spider -p 'test_*.py' -v
```

The spider respects `robots.txt`, identifies itself, uses a one-second per-domain delay, limits per-domain concurrency to one, enables AutoThrottle, and stops after five pages. These are safety bounds, not permission to scrape a target; verify current terms and robots policy before each real use. Tests use synthetic HTML/items and temporary SQLite databases without contacting the target. PostgreSQL export and backup/restore are separate patterns with their own disposable database gates; see [PostgreSQL operations](#postgresql-operations). Do not infer live-target compatibility, long-running crawl reliability, off-host recovery, or production ingestion from the local tests.

## Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | [`01-first-spider`](examples/01-first-spider/README.md) | Implemented; offline tests cover provenance, validation/deduplication, and summary output | CSS selectors, pagination, UTC provenance, schema/URL validation, per-run or persistent deduplication, crawl-quality summaries, and restart-safe JSONL export |
| 02 | `02-robots-delay` | Planned | Robots compliance, delays, and polite crawling settings |
| 03 | `03-pipelines` | Partially covered by pattern 01 | Required-field/URL validation, in-memory duplicate filtering, and optional SQLite persistence across restarts |
| 04 | [`04-postgres-export`](examples/04-postgres-export/README.md) | Implemented; fake-connection unit tests and PostgreSQL 15 service-container integration tests | Parameterized inserts, UTC validation, per-item transactions, URL idempotency, migration guidance, connection timeout, and secret handling |

## Quick start

Requires Python 3.11 or newer. Install the pinned Scrapy dependency and run the example from the repository root:

```sh
python -m pip install -r examples/01-first-spider/requirements.txt
scrapy runspider examples/01-first-spider/spider.py -O products.json
```

The spider respects `robots.txt`, identifies itself, uses a one-second per-domain delay, limits per-domain concurrency to one, enables AutoThrottle, and stops after five pages. By default, the enabled pipelines attach UTC extraction provenance and reject malformed/incomplete records and duplicates within a single run. Persistent SQLite deduplication, JSON crawl summaries, and the SQLite-backed JSONL snapshot exporter are opt-in. The exporter uses a fixed allowlisted schema and preserves the previous snapshot if replacement fails. Tests run against synthetic HTML/items and temporary SQLite databases without contacting the target site:

```sh
python -m unittest discover -s examples/01-first-spider -p 'test_*.py' -v
```

## Repository layout

```text
scrapy-cookbook/
├── .github/workflows/examples.yml
├── examples/01-first-spider/
│   ├── README.md
│   ├── requirements.txt
│   ├── pipeline.py
│   ├── sqlite_pipeline.py
│   ├── jsonl_export_pipeline.py
│   ├── spider.py
│   ├── test_pipeline.py
│   ├── test_spider.py
│   ├── test_sqlite_pipeline.py
│   └── test_jsonl_export_pipeline.py
├── examples/04-postgres-export/
│   ├── README.md
│   ├── OPERATIONS.md
│   ├── requirements.txt
│   ├── 001_create_scraped_products.sql
│   ├── postgres_pipeline.py
│   └── test_postgres_pipeline.py
├── README.md
└── LICENSE
```

## PostgreSQL operations

The optional PostgreSQL pattern includes a [backup and restore runbook](examples/04-postgres-export/OPERATIONS.md) and an automated disposable-database restore smoke test in CI. The test verifies restored records, selected schema objects, and least-privilege runtime access. See the [application configuration recovery guide](docs/APPLICATION-CONFIGURATION-RECOVERY.md) and [recovery drill record](docs/POSTGRES-RECOVERY-DRILL-RECORD.md) for service-level recovery evidence; these documents do not certify production readiness.

## Roadmap

- PostgreSQL service-container coverage includes failed-write rollback recovery and a versioned migration from the documented legacy schema missing `first_seen_utc`. The pipeline now discards its connection after a commit error because the transaction outcome can be uncertain, and does not retry automatically. Automated backup/restore smoke coverage and post-restore least-privilege checks are implemented. Remaining gaps include live network-interruption testing, broader legacy-schema coverage, and deployment-specific recovery evidence for configuration, secrets, and external dependencies.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## More from this series

- [theharvester-cookbook](https://github.com/ZQM-Computing/theharvester-cookbook) — Passive reconnaissance: domains, emails, and hosts from public sources
- [spiderfoot-cookbook](https://github.com/ZQM-Computing/spiderfoot-cookbook) — Passive OSINT automation as a service
- [duckdb-spatial-cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) — Analytical geospatial SQL with DuckDB Spatial

## Validation

The `examples.yml` workflow runs Python 3.11 tests for the first spider, fake-connection PostgreSQL pipeline contracts, PostgreSQL 15 service-container integration tests, and a disposable-database backup/restore smoke test. Coverage includes provenance enrichment, validation/deduplication, crawl summaries, JSONL export behavior, parameterized PostgreSQL writes, and selected restore/least-privilege checks. It does not validate long-running live crawls, every target site's current policies, off-host backup recovery, production secrets/networking, or downstream production ingestion. See the workflow and pattern-specific test files for exact coverage.

## Coordinate reference systems and spatial semantics

The first spider extracts product-catalog fields and does not model geographic coordinates. No repository-wide CRS/SRID, axis order, or measurement units are established. If future crawls collect geospatial records, preserve source coordinate semantics, CRS, axis order, units, timestamp/timezone, and any geocoding/reprojection lineage; do not infer coordinates from place names or page text without a separately validated method.

## Data provenance and licensing

The first target is the educational Books to Scrape site; synthetic HTML/items are used for offline tests. The pipeline adds UTC extraction time and spider identity while preserving source fields. The optional crawl summary is an operational aid, not a complete audit log: some logged extraction failures may not appear as dedicated summary categories. JSONL export uses a fixed allowlisted schema and excludes unexpected item fields. For every real source, document permission/terms, robots policy, retrieval time, source URL, source license, schema version, and retention. Repository code is MIT-licensed; scraped content remains subject to the source site's rights and terms.

## Performance and operational limits

The first spider is bounded to five pages, one concurrent request per domain, a one-second per-domain delay, and AutoThrottle. SQLite persistent deduplication is a single-host/small sequential-ingestion option, not distributed coordination; concurrent writers may contend on file locks. CI validates selected local behavior and PostgreSQL 15 integration, not large crawl throughput, long-running stability, target rate limits, off-host recovery, or production ingestion. Benchmark cautiously and respect the target's limits.

## Security

Scrape only sources you are authorized to access and respect robots.txt, terms, and rate limits. Keep credentials and private endpoints outside source control. The PostgreSQL pattern uses parameterized writes and secret/configuration handling; use least-privilege roles and managed secrets. Treat scraped content as untrusted, validate URLs, reject embedded URL credentials, and review output/summary/backup artifacts for personal or sensitive data. The JSONL exporter deliberately allowlists fields; preserve that boundary when changing the schema. Use disposable databases for destructive integration tests and never point test cleanup at production.

## Relationships

- **Structured extraction alternative:** [theHarvester cookbook](https://github.com/ZQM-Computing/theharvester-cookbook), [SpiderFoot cookbook](https://github.com/ZQM-Computing/spiderfoot-cookbook), and [Amass cookbook](https://github.com/ZQM-Computing/amass-cookbook) cover separate passive reconnaissance fixtures; they are not dependencies.
- **Analytical destinations:** [PostGIS cookbook](https://github.com/ZQM-Computing/postgis-cookbook) and [DuckDB Spatial cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) document database-side spatial analysis; the Scrapy PostgreSQL pattern is not a geospatial integration by itself.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series.

## Maintenance

Maintained independently by ZQM Computing. The first spider pins Scrapy 2.19.0 and requires Python 3.11+. The PostgreSQL integration workflow uses PostgreSQL 15 and Python 3.11. Recheck source-site terms and robots policy before each live crawl, and rerun the relevant unit, integration, and restore tests after dependency/schema changes.

## License

MIT — see [LICENSE](LICENSE). Scraped content, source-site terms, Scrapy, and database dependencies retain their own rights and terms.
