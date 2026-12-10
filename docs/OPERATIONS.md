# Operations guide

## Setup
Use an isolated Python 3.11 or 3.12 environment. Install `requirements.txt`, install Playwright Chromium using `python -m playwright install chromium`, then copy `.env.example` to `.env`. Supply only the credentials required for the verticals you use. Never commit secrets or service-account JSON.

## Collection and storage
Run `python -m src.pipeline --vertical startups` to collect startup records. The `products`, `papers`, `jobs` and `news` options select individual crawlers. `all` runs those five base verticals; `product_directory` and `product_sites` are separate enrichment passes. `--reset` clears saved checkpoint state for the selected crawler, not stored records. SQLite is the only implemented database backend. Back up the database before operational changes and do not share a local SQLite file across uncoordinated distributed workers.

## Export
Start with `python -m src.pipeline --vertical export --dry-run`. This writes six CSV files under `data/export/`. The non-dry-run path requires the spreadsheet ID and service-account credentials. It replaces contents of named tabs; use a dedicated spreadsheet. Public link sharing is opt-in through `EXPORT_MAKE_PUBLIC=1`; leaving it off does not revoke previous public permissions. External data and model output must be reviewed before publication. Open CSVs as data rather than allowing untrusted cells to execute spreadsheet formulas.

## Troubleshooting
- Missing modules: install requirements in the active environment.
- Browser errors: install the Playwright Chromium binary.
- HTTP 429 or provider quota: respect source limits and reduce concurrency; avoid repeated retries that violate source policies.
- Empty jobs or news: check UTC publication dates and the strict 24-hour filter.
- Database URL error: use a `sqlite:///` URL.
- Export permission error: verify sheet ID and the service account's editor access.

Use only sources and data you are authorized to access, observe applicable source terms, and do not bypass access restrictions.
