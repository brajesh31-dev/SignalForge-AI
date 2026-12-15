# SignalForge AI

<p align="center">
  <img src="assets/branding/banner.svg" alt="SignalForge AI by Brajesh Kumar — collect, normalize, resolve and export AI ecosystem signals" width="100%">
</p>

<p align="center">
  <a href="https://github.com/brajesh31-dev/SignalForge-AI/actions/workflows/ci.yml"><img alt="Python CI" src="https://github.com/brajesh31-dev/SignalForge-AI/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-blue.svg"></a>
  <a href="INSTALLATION.md"><img alt="Python 3.11 and 3.12" src="https://img.shields.io/badge/Python-3.11%20%7C%203.12-3776AB?logo=python&logoColor=white"></a>
  <a href="docs/data-schema.md"><img alt="Schema 1.0" src="https://img.shields.io/badge/Schema-1.0-0891b2"></a>
  <a href="docs/pipeline.md"><img alt="SQLite" src="https://img.shields.io/badge/Storage-SQLite-003B57?logo=sqlite"></a>
</p>

<p align="center"><strong>AI Ecosystem Intelligence Engine — collect, normalize, resolve and export.</strong></p>

<p align="center">
<a href="https://brajesh31.com/">Portfolio</a> ·
<a href="https://github.com/brajesh31-dev">Brajesh Kumar on GitHub</a> ·
<a href="docs/README.md">Documentation</a> ·
<a href="INSTALLATION.md">Quick start</a> ·
<a href="https://github.com/brajesh31-dev/SignalForge-AI/issues">Issues</a>
</p>

SignalForge AI is an asynchronous Python ingestion pipeline that discovers AI startups, products, research papers, jobs and news; validates and normalizes data; resolves company identities; filters recent signals; and exports structured records to CSV or Google Sheets. It is developed and maintained by **Brajesh Kumar**, previously known as **brajesh31**, publishing as **brajesh31-dev**.

The software prioritizes source-provided facts over model inference. Local SQLite persists records, checkpoints and model cache entries; external model providers fill selected information gaps. It is a CLI engineering project, not a hosted dashboard or distributed production service.

## Table of contents

- [Project overview](#project-overview)
- [Key features](#key-features)
- [Signal coverage](#signal-coverage)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [CLI reference](#cli-reference)
- [Worked examples](#worked-examples)
- [Data contracts and exports](#data-contracts-and-exports)
- [LLM orchestration](#llm-orchestration)
- [Entity resolution and freshness](#entity-resolution-and-freshness)
- [Reliability and performance](#reliability-and-performance)
- [Historical benchmark results](#historical-benchmark-results)
- [Security and privacy](#security-and-privacy)
- [Testing and automation](#testing-and-automation)
- [Execution and deployment](#execution-and-deployment)
- [Troubleshooting](#troubleshooting)
- [Documentation library](#documentation-library)
- [Project limits and roadmap](#project-limits-and-roadmap)
- [Contributing](#contributing)
- [Maintainer and citation](#maintainer-and-citation)
- [License](#license)

## Project overview

Collecting useful AI ecosystem signals requires reconciling different source formats, publication dates, company aliases, missing fields and changing upstream quotas. SignalForge AI treats those as engineering boundaries rather than asking an LLM to invent a uniform answer. It normalizes known facts into a versioned schema, records entity resolution decisions, and uses optional model enrichment only when necessary.

| Engineering objective | Implementation |
| --- | --- |
| Structured collection | Source-specific asynchronous crawlers |
| Reliable fetching | Per-host rate controls, bounded retries, fallback transports |
| Consistent records | Pydantic schema 1.0 and SQLite upserts |
| Entity consistency | Domain and name resolution with mapping decisions |
| Time-sensitive signals | UTC date parsing and rolling 24-hour filtering for jobs/news |
| Efficient enrichment | Cached, batched model requests and provider fallback |
| Portable outputs | Six CSV tables and optional Google Sheets |

## Key features

- Five primary ingestion verticals plus product directory and product site enrichment.
- Concurrent asynchronous fetching within a selected crawler.
- Content-hash upserts, persisted checkpoints and LLM response cache.
- Domain-aware entity matching and near-duplicate content detection.
- Provider-aware token budgeting, compression, fallback and circuit breakers.
- Structured logging, run metrics, local CSV-only export and opt-in public Sheet sharing.
- Unit and regression tests plus a Python-version CI matrix.
- Maintainer-owned branding and local architecture documentation.

## Signal coverage

| Signal | Sources in the implementation | Output |
| --- | --- | --- |
| Startups | YC directory via Algolia | Company metadata and AI classification |
| Research papers | arXiv, Hugging Face and GitHub | Paper metadata, repository URL and stars where available |
| Products | Product Hunt GraphQL | Product and pricing records |
| Product directory | There's An AI For That | Explicit directory pricing labels and product upgrades |
| Product sites | Product websites | Domain and site-grounded pricing evidence |
| Jobs | Greenhouse, Ashby, Lever, RemoteOK, Remotive, We Work Remotely | Company, date, remote status and role family |
| News | TechCrunch AI, VentureBeat, The Verge AI, MIT Technology Review AI and Hacker News | Article metadata, text, summaries and entities |

Upstream source names describe integrations, not endorsements or access guarantees. Use only authorized access and respect provider and source terms.

## Architecture

### Current implemented pipeline

~~~mermaid
flowchart LR
    CLI[CLI and environment] --> C[Vertical crawler]
    C --> F[Async fetch and retry]
    F --> N[Normalize and validate]
    N --> R[Resolve entities and dedup as applicable]
    R --> L[Optional LLM enrichment]
    L --> DB[(SQLite records and cache)]
    DB --> EX[Separate export command]
    EX --> CSV[Local CSV files]
    EX --> GS[Optional Google Sheets]
~~~

The all command executes the five base verticals sequentially; each crawler manages its own asynchronous work. Checkpoints allow supported sources to resume. A failing vertical is logged without preventing attempts at the other selected verticals; the process reports a nonzero exit code on failure.

### Distributed scale design (proposed)

![Proposed SignalForge AI architecture with distributed queues, workers and PostgreSQL storage; not the current SQLite implementation](docs/architecture.png)

The retained architecture artifacts predate the SignalForge AI rebrand. The original architecture document proposes queue-based partitioning, distributed deduplication, PostgreSQL JSONB and additional graph/vector capabilities for a 500,000-record design target. Those components are not implemented today. See [architecture design](docs/architecture.md), [diagram source](docs/architecture.mmd) and the [architecture PDF](architecture.pdf). The [pipeline guide](docs/pipeline.md) documents current code.

## Technology stack

| Technology | Responsibility |
| --- | --- |
| Python / asyncio | CLI and asynchronous execution |
| HTTPX, curl_cffi, Playwright | Fetching and browser-based rendering when authorized |
| Pydantic | Structured record and response validation |
| SQLite | Local record persistence, checkpoints and cache |
| dateparser, RapidFuzz | Date normalization and entity matching |
| feedparser, trafilatura | Feed and article processing |
| Gemini, Groq, GitHub Models, OpenRouter | Configurable model providers |
| gspread | Google Sheets integration |
| pytest, pytest-asyncio | Automated tests |
| GitHub Actions | Compilation and test verification |

See [requirements.txt](requirements.txt) for the dependency declaration. Provider access and model identifiers are configurable and may change upstream.

## Repository structure

~~~text
.
├── assets/branding/banner.svg
├── architecture.pdf
├── docs/
│   ├── architecture.md
│   ├── architecture.mmd
│   ├── architecture.png
│   ├── configuration.md
│   ├── data-schema.md
│   ├── llm-gateway.md
│   ├── pipeline.md
│   └── ...
├── scripts/
│   ├── build_docs.py
│   ├── llm_smoke.py
│   └── playwright_demo.py
├── src/
│   ├── config.py
│   ├── pipeline.py
│   ├── models.py
│   ├── crawlers/
│   ├── freshness/
│   ├── llm/
│   ├── resolver/
│   └── storage/
├── tests/
├── .github/
├── .env.example
├── requirements.txt
├── CITATION.cff
├── LICENSE
└── README.md
~~~

| Change area | Start here |
| --- | --- |
| Collection | src/crawlers/ and src/pipeline.py |
| Schema | src/models.py |
| Freshness and duplicate handling | src/freshness/ |
| Model gateway | src/llm/ |
| Canonical company names | src/resolver/ |
| Persistence and exports | src/storage/ |
| Operational diagnostics | src/metrics.py, src/logging_setup.py |
| Repository identity | assets/branding/, AUTHORS.md, CITATION.cff |
| Quality checks | tests/, .github/workflows/ci.yml |

## Installation

Use Python 3.11 or 3.12, matching the CI matrix. A browser binary is required only for browser-based collection and documentation rendering.

~~~bash
git clone https://github.com/brajesh31-dev/SignalForge-AI.git
cd SignalForge-AI
python -m venv .venv
~~~

Activate the environment on Linux/macOS:

~~~bash
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m playwright install chromium
cp .env.example .env
~~~

On Windows PowerShell:

~~~powershell
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m playwright install chromium
Copy-Item .env.example .env
~~~

Use the environment's Python for subsequent commands. See [installation](INSTALLATION.md) for prerequisites and [troubleshooting](TROUBLESHOOTING.md) for platform-specific issues.

## Configuration

Configure only integrations you intend to use. Never commit the real .env file, service-account JSON or collected data.

| Environment variable | Default / purpose |
| --- | --- |
| GEMINI_API_KEY | Optional Gemini key |
| GROQ_API_KEY | Optional Groq key |
| OPENROUTER_API_KEY | Optional OpenRouter key |
| GITHUB_TOKEN | Repository lookup and optional GitHub Models |
| PRODUCT_HUNT_TOKEN | Product Hunt API credentials |
| GOOGLE_APPLICATION_CREDENTIALS | Google service-account file path (or GOOGLE_SERVICE_ACCOUNT_JSON) |
| GOOGLE_SHEET_ID | Dedicated spreadsheet ID |
| DB_URL | sqlite:///data/pipeline.db |
| CONCURRENCY | 16 |
| PER_DOMAIN_RPS | 4 |
| EXPORT_MAKE_PUBLIC | 0 (public sharing disabled by default) |
| GITHUB_MODELS | 0 (optional integration disabled by default) |

See [configuration reference](docs/configuration.md) for all supported model overrides and aliases. Leaving public sharing disabled does not revoke earlier permissions on an existing spreadsheet.

## CLI reference

~~~bash
python -m src.pipeline --help
python -m src.pipeline --vertical startups --limit 100
python -m src.pipeline --vertical papers --limit 100
python -m src.pipeline --vertical products --limit 100
python -m src.pipeline --vertical jobs
python -m src.pipeline --vertical news
python -m src.pipeline --vertical export --dry-run
~~~

| Argument | Meaning |
| --- | --- |
| --vertical | Required; select one runner |
| --limit N | Positive collection target for supported runners, not a universal hard cap |
| --reset | Clear the selected checkpoint; does not erase records |
| --log-level | Logging level, INFO by default |
| --dry-run | Export locally to CSV without remote Sheet write; not a no-network flag for crawlers |

Additional runners: product_directory, product_sites, export and all. The all runner does not implicitly execute product enrichment or export.

## Worked examples

### Verify a new local environment

~~~bash
python -m pip check
python -m compileall -q src scripts tests
python -m pytest -q
python -m src.pipeline --vertical export --dry-run
~~~

The CSV-only command can create an empty database and header-only outputs. This tests the local storage and export path without sending a Sheet request. Inspect data/export/ before collecting from live sources.

### Collect and enrich products

Configure authorized Product Hunt access, then run the following operations independently. The directory and website passes depend on available, permitted upstream data; a limit is not a guaranteed record count.

~~~bash
python -m src.pipeline --vertical products --limit 100
python -m src.pipeline --vertical product_directory --limit 100
python -m src.pipeline --vertical product_sites
python -m src.pipeline --vertical export --dry-run
~~~

Inspect pricing provenance and unresolved values instead of treating every inferred label as verified. Keep credentials and collected records local.

### Investigate a missing recent signal

1. Find the original source date and compare it with UTC now.
2. Inspect date parsing and any first-seen fallback; do not equate first sighting with confirmed publication.
3. Check the canonical URL and duplicate detection.
4. Inspect the stored record and the exporter freshness window.
5. Reproduce the behavior with a synthetic test before changing the crawler.

### Recover a supported collection checkpoint

Back up the SQLite database and stop other writers before recovery. Use a reset only when intentionally restarting the checkpoint:

~~~bash
python -m src.pipeline --vertical startups --reset --limit 100
~~~

Existing records are not deleted by this command. Repeated collection may update them through deduplication and upserts.

### Inspect live model fallback

~~~bash
python scripts/llm_smoke.py
~~~

This makes real requests to configured providers, may consume quota and deliberately checks fallback behavior. It is not required for the default unit test suite.

## Data contracts and exports

Pydantic models define schemaVersion 1.0, source name and URL, collection time, recordType and content. Publication timestamps are separate from local collection timestamps.

| Export tab | Content |
| --- | --- |
| Startups | Canonical startup data and AI classification |
| Products | Product metadata and selected pricing |
| Research Papers | Paper, authors, repositories and stars |
| Jobs | Recent role signals |
| News | Recent articles and enrichment |
| Entity Mapping Log | Canonical mapping decisions |

The exporter flattens selected fields and includes record_json, subject to its size handling. Job and news freshness is checked again at export time. Local CSV outputs are written under data/export/. Live Sheets export rewrites the named tabs; use a dedicated Sheet with a least-privilege service account and preview CSV output first.

~~~bash
python -m src.pipeline --vertical export --dry-run
# With authorized Sheet credentials configured:
python -m src.pipeline --vertical export
~~~

Read [data schema](docs/data-schema.md) and [operations](docs/OPERATIONS.md) for field contracts, storage and access considerations.

## LLM orchestration

Structured API fields and deterministic rules take priority. The model gateway assembles the configured provider chain, estimates token use, compresses or splits inputs, and caches responses by content. Gemini, Groq (including its small-model tier), optional GitHub Models and OpenRouter can participate based on configuration.

| Condition | Gateway strategy |
| --- | --- |
| Cache hit | Reuse cached response |
| Large input | Token estimation, compression and splitting |
| 413 | Reduce input budget |
| 429 | Bounded retries and provider fallback |
| Provider unavailable | Try an eligible provider |
| Repeated failures | Circuit breaker and eventual failure reporting |

Pricing and news paths use batching where implemented, up to 15 items in relevant requests. Model responses can still be wrong; preserve uncertainty and source evidence. See [LLM gateway](docs/llm-gateway.md).

## Entity resolution and freshness

The resolver uses domain evidence, exact normalized names, compact names, core names and fuzzy matching, with conservative handling of ambiguous short names. Mapping decisions are persisted for inspection.

Dates are normalized to UTC using feed values, HTML metadata, structured dates or time tags where available. First-seen fallback is a heuristic. Jobs and news use a rolling 24-hour window, with a small future-clock tolerance in the date utility.

Canonical-URL hashing and banded 64-bit simhash help detect duplicates. This does not guarantee global exactly-once processing or perfect entity matching. Review false positives, changed source content and ambiguous aliases before modifying resolver rules.

## Reliability and performance

SignalForge AI combines per-domain rate controls, asynchronous I/O, retry handling and checkpoint state. SQLite uses WAL where supported, and storage is serialized through the Database interface. Keep a single coordinated local database deployment; do not infer multi-node safety from the architecture proposal.

| Operational signal | Interpret it as |
| --- | --- |
| HTTP 429 | Quota/rate restriction; respect Retry-After and reduce pressure |
| HTTP 413 | Input size exceeded provider limit |
| Cache hit | Reused model response, not independent validation |
| Duplicate | Existing URL or similar content under dedup rules |
| Vertical failure | Logged error and unsuccessful process status |
| Empty recent export | Possibly no qualifying records, stale sources or missing dates |

## Historical benchmark results

Reported observations from the original project archive dated 2026-11-21, retained for provenance. They are not independently reproduced results or current service-level guarantees.

| Vertical | Reported result |
| --- | --- |
| Startups | 6,406 in approximately 25 s; 2,897 AI exported |
| Research papers | 1,303 with GitHub URL in approximately 40 s; 1,264 with stars |
| Products | 1,885 stored; 1,301 exported |
| Jobs | 114 within the last 24 hours |
| News | 152 within the last 24 hours |
| Entity log | 2,446 decisions |

Reproduction requires documenting the exact commit, source availability, credentials, concurrency, date window, hardware, cache state and resulting record counts. The 500,000-record architecture is a scale proposal rather than a measured result.

## Security and privacy

- Keep .env, credentials, database files and real exports outside source control.
- Respect source terms, authorization, access restrictions and quotas.
- Treat web content and LLM responses as untrusted data.
- Review provider data handling before sending excerpts and avoid unnecessary personal data.
- Use a dedicated spreadsheet; public sharing is explicitly opt-in.
- Review CSV contents safely before opening them in a spreadsheet application.

See [security policy](SECURITY.md), [privacy](PRIVACY.md), [disclaimer](DISCLAIMER.md) and [accessibility](ACCESSIBILITY.md).

## Testing and automation

The [Python CI workflow](.github/workflows/ci.yml) installs dependencies, compiles source, scripts and tests, and executes pytest on Python 3.11 and 3.12. Its live badge reflects repository workflow status. It does not validate external provider credentials, production throughput or live data accuracy.

~~~bash
python -m pytest -q
python -m pytest tests/test_base_crawler.py tests/test_dates.py -q
python -m pytest tests/test_orchestrator.py tests/test_resolver.py tests/test_export.py -q
~~~

| Automation | Purpose |
| --- | --- |
| Python CI | Compilation and unit/regression tests |
| Deploy project showcase | Validate a restricted static artifact and publish to GitHub Pages once enabled |
| Dependabot configuration | Weekly dependency and GitHub Actions update checks |
| CODEOWNERS | Maintainer review ownership |
| Issue and PR templates | Reproducible, privacy-aware contributions |

See [testing guide](docs/testing.md) and [Actions history](https://github.com/brajesh31-dev/SignalForge-AI/actions).

## Execution and deployment

Run from a verified source checkout on an authorized workstation or managed Python worker. The static project showcase lives in [site/](site/). It describes the pipeline, but does not execute live crawlers or expose collected data. GitHub Pages deployment requires enabling the Actions publishing source in repository settings; the intended public URL is https://brajesh31-dev.github.io/SignalForge-AI/. No live ingestion service or package registry release is implied. Live collection must be configured separately from automated tests. Use a local scheduler or controlled service only after reviewing concurrency, backups, source access and credentials.

Regenerate the architecture assets if you intentionally change the source diagram or document:

~~~bash
python scripts/build_docs.py
~~~

The builder requires Chromium and the pinned Mermaid CDN dependency. Existing architecture artifacts are retained until regenerated and reviewed.

See [execution guide](docs/deployment.md), [project handoff](PROJECT_HANDOFF.md) and [publication checklist](docs/PUBLICATION.md).

## Troubleshooting

| Symptom | First check |
| --- | --- |
| Missing Python module | Active interpreter and requirements |
| Missing Chromium | Playwright browser installation |
| Missing data | Source availability, credentials and date windows |
| Provider failure | Key, model access, quota and fallback logs |
| Database error | SQLite URL, write access and other writers |
| Google Sheets error | Sheet ID, service-account editor permission |
| Unexpected duplicate | Canonical URL or resolver/dedup decisions |

See the full [troubleshooting guide](TROUBLESHOOTING.md) and [FAQ](FAQ.md).

## Documentation library

| Guide | Focus |
| --- | --- |
| [Documentation index](docs/README.md) | Navigation across the project |
| [Installation](INSTALLATION.md) | Windows and Linux/macOS setup |
| [Pipeline](docs/pipeline.md) | Implemented module and data flow |
| [Architecture](docs/architecture.md) | Proposed scale design |
| [Configuration](docs/configuration.md) | Environment variables |
| [Data schema](docs/data-schema.md) | Record contract and examples |
| [LLM gateway](docs/llm-gateway.md) | Provider behavior |
| [Operations](docs/OPERATIONS.md) | Runtime, verified SQLite backups and safe spreadsheet exports |
| [SQLite backup procedure](docs/OPERATIONS.md#back-up-and-verify-a-local-sqlite-snapshot) | Make and verify a private snapshot before maintenance |
| [Testing](docs/testing.md) | Compatibility and verification |
| [Deployment](docs/deployment.md) | Controlled execution |
| [Maintenance](docs/maintenance.md) | Change and review procedures |
| [SEO and branding](docs/seo.md) | Canonical maintainer identity |
| [Project handoff](PROJECT_HANDOFF.md) | Operational transfer |
| [Publication](docs/PUBLICATION.md) | Release readiness |

## Project limits and roadmap

The current storage backend is SQLite only. PostgreSQL, distributed queues, vector and graph storage and large-scale load validation are future work. External data coverage is limited by source access and availability; provider classifications and directory pricing are not guaranteed accurate. The project does not claim live deployment or production SLAs. See [ROADMAP.md](ROADMAP.md).

## Contributing

Review [contribution guidelines](CONTRIBUTING.md), [code of conduct](CODE_OF_CONDUCT.md) and [support](SUPPORT.md). Keep changes focused, test schema and checkpoint compatibility, and include redacted evidence. Report vulnerabilities privately according to [SECURITY.md](SECURITY.md). See [CHANGELOG.md](CHANGELOG.md) for the change history.

## Maintainer and citation

**Brajesh Kumar** — AI engineering, data pipelines and software development.

| Identity | Link |
| --- | --- |
| GitHub | [brajesh31-dev](https://github.com/brajesh31-dev) |
| Previous handle | brajesh31 |
| Portfolio | [brajesh31.com](https://brajesh31.com/) |
| Project | [SignalForge AI](https://github.com/brajesh31-dev/SignalForge-AI) |

See [AUTHORS.md](AUTHORS.md), [MAINTAINERS.md](MAINTAINERS.md) and [CITATION.cff](CITATION.cff) for attribution and citation. GitHub may display the integration identity for automated commits; commit metadata is not rewritten.

## License

MIT — Copyright (c) 2026 Brajesh Kumar. See [LICENSE](LICENSE). External sources, article contents, research authorship, dependencies and provider outputs remain subject to their applicable terms and rights.

<p align="center"><strong>SignalForge AI · Brajesh Kumar · brajesh31-dev</strong></p>
