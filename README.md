# GraphOne AI Signal Pipeline

Maintained by [Brajesh Kumar (brajesh31-dev)](https://github.com/brajesh31-dev) · [MIT License](LICENSE)

> **Import status:** the repository is being populated from the maintainer's local source. Some modules and architecture assets are not present yet. Do not treat this branch as a runnable release until the import and CI verification are complete.

Async, fault-tolerant pipeline that collects **startups, products, research papers, jobs and news**, normalises them
to schema `1.0` JSON in SQLite (PostgreSQL is a proposed extension, not implemented), and exports six tabs to CSV and optionally Google Sheets:
**Startups, Products, Research Papers, Jobs, News, Entity Mapping Log**.

Architecture and scaling to 500k, 413/429 handling, distributed dedup and storage: see the [documentation index](docs/README.md).

## Contents

- [Setup](#setup)
- [Run](#run)
- [Design overview](#design-overview)
- [Historical results](#results-reported-in-the-original-archive-2026-11-21)
- [Known limitations](#known-limitations)
- [Project documentation](#project-documentation)
- [License](#license)

## Setup

```bash
python -m venv .venv
.venv/Scripts/pip install -r requirements.txt        # Linux/macOS: .venv/bin/pip
.venv/Scripts/playwright install chromium
cp .env.example .env                                  # then fill in keys
```

`.env` (never committed; `.env` and the service-account JSON are in `.gitignore`):

| Variable | Used for |
|---|---|
| `GEMINI_API_KEY`, `GROQ_API_KEY`, `OPENROUTER_API_KEY` | LLM chain (any subset works; order Gemini -> Groq -> Groq small -> OpenRouter) |
| `GITHUB_TOKEN` | GraphQL star lookups for papers (without it: Hugging Face star fallback) |
| `PRODUCT_HUNT_TOKEN` | Product Hunt GraphQL |
| `GOOGLE_APPLICATION_CREDENTIALS`, `GOOGLE_SHEET_ID` | Sheet export (share the sheet with the service-account e-mail as Editor) |
| `DB_URL`, `CONCURRENCY`, `PER_DOMAIN_RPS` | SQLite storage and rate limits (default `sqlite:///data/pipeline.db`) |
| `EXPORT_MAKE_PUBLIC` | Set `1` only if you explicitly want anyone-with-link reader sharing (default off) |
| `GITHUB_MODELS` | Optional GitHub Models provider, enabled with `1` |

## Run

```bash
python scripts/llm_smoke.py
python -m src.pipeline --vertical <name> [--limit N] [--reset] [--dry-run] [--log-level INFO]
python -m pytest
python scripts/build_docs.py
```

| `--vertical` | What it does |
|---|---|
| `startups` | YC directory via Algolia, partitioned by batch; flags `is_ai` |
| `papers` | arXiv in 7-day windows until >= 1,000 have a GitHub repo, then stars (GraphQL, 100 repos/query; HF fallback); handles renamed/deleted repos |
| `products` | Product Hunt AI topic; rule + batched LLM pricing |
| `product_directory` | Directory pricing labels mapped deterministically, deduped/upgraded against stored products |
| `product_sites` | Quality pass for website/domain and site-grounded pricing |
| `jobs` | Greenhouse, Ashby, Lever, RemoteOK, Remotive, WWR; strict 24 h; LLM only for role family / remote gaps |
| `news` | TechCrunch AI, VentureBeat, The Verge AI, MIT TR, Hacker News; strict 24 h; text, summary, entities |
| `export` | Writes six tabs and `data/export/*.csv`; `--dry-run` skips the Sheet |
| `all` | Startups, products, papers, news, jobs |

The startup, paper, Product Hunt and product-directory crawlers save checkpoints. Storage uses content-hash upserts. Runs report metrics. `--limit` applies to supported collection targets, not all runners. Export rewrites the named tabs; use a dedicated spreadsheet and `--dry-run` first.

## Design overview

* Structured fields first, LLM only for gaps; results cached by content hash.
* Fetch tiers: HTTP client and browser fallback; 429/5xx retried with Retry-After / full jitter; per-host rate limits. Respect source access restrictions and terms.
* LLM gateway: token pre-estimation, compression, split/merge, budget halving on 413, 15 items per call, per-provider circuit breakers.
* Entity resolver: domain -> exact -> compact -> core -> fuzzy -> new. Generic single-word names are ambiguous and need a domain or AI-context signal, otherwise a new canonical is created and logged.
* Freshness and dedup: UTC-normalised dates, canonical-URL hash and banded simhash.

## Results reported in the original archive (2026-11-21)

These historical figures have not been independently reproduced.

| Vertical | Result |
|---|---|
| Startups | 6,406 in ~25 s; 2,897 AI exported |
| Papers | 1,303 with GitHub URL in ~40 s; 1,264 with stars |
| Products | 1,885 stored; 1,301 exported (grounded pricing) |
| Jobs | 114 in the last 24 h |
| News | 152 in the last 24 h |
| Entity log | 2,446 decisions |

## Known limitations

External source APIs, rate limits, pricing labels and service availability vary. Product Hunt redirects can prevent domain resolution. Directory pricing labels are not guaranteed to be independently accurate. Some job sources delay results beyond the strict 24-hour window. LLM free tiers are quota-limited; optional provider behavior depends on credentials and access. SQLite is the only implemented backend; distributed queues, PostgreSQL and graph storage are proposed extensions.

## Project documentation

- [Documentation index](docs/README.md)
- [Operations](docs/OPERATIONS.md)
- [Contributing](CONTRIBUTING.md)
- [Security](SECURITY.md)
- [Accessibility](ACCESSIBILITY.md)
- [Support](SUPPORT.md)
- [Code of conduct](CODE_OF_CONDUCT.md)
- [Changelog](CHANGELOG.md)
- [Publication checklist](docs/PUBLICATION.md)

## License

MIT — Copyright (c) 2026 Brajesh Kumar. Third-party services, external data and dependencies remain subject to their own terms.
