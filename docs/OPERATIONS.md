# Operations guide

## Setup
Use an isolated Python 3.11 or 3.12 environment. Install `requirements.txt`, install Playwright Chromium using `python -m playwright install chromium`, then copy `.env.example` to `.env`. Supply only the credentials required for the verticals you use. Never commit secrets or service-account JSON.

## Collection and storage
Run `python -m src.pipeline --vertical startups` to collect startup records. The `products`, `papers`, `jobs` and `news` options select individual crawlers. `all` runs those five base verticals; `product_directory` and `product_sites` are separate enrichment passes. `--reset` clears saved checkpoint state for the selected crawler, not stored records. SQLite is the only implemented database backend. Back up the database before operational changes and do not share a local SQLite file across uncoordinated distributed workers.

## Export
Start with `python -m src.pipeline --vertical export --dry-run`. This writes six CSV files under `data/export/`. The non-dry-run path requires the spreadsheet ID and service-account credentials. It replaces contents of named tabs; use a dedicated spreadsheet. Public link sharing is opt-in through `EXPORT_MAKE_PUBLIC=1`; leaving it off does not revoke previous public permissions. External data and model output must be reviewed before publication. Open CSVs as data rather than allowing untrusted cells to execute spreadsheet formulas.

## Back up and verify a local SQLite snapshot

Back up before a schema change, dependency upgrade or large collection run. Use a database-aware backup rather than copying only the main file while SQLite is writing. Keep the backup private: it can contain collected records, checkpoints and cached responses.

1. Confirm the database path in your local configuration. The default path is `data/pipeline.db`; set the command below to match your actual path.
2. Create a private backup directory outside the repository. Use a dated destination that does not exist yet.
3. Run the commands from a trusted local shell with the SQLite CLI installed.

```bash
sqlite3 -readonly data/pipeline.db ".backup '/path/to/private-backups/pipeline-2026-12-15.db'"
sqlite3 -readonly /path/to/private-backups/pipeline-2026-12-15.db "PRAGMA integrity_check;"
```

The integrity check should print `ok`. An integrity check tests the database structure, not the completeness of its records. To rehearse recovery, use a **disposable copy** of the backup in a separate local workspace. Run the SQLite integrity check again against that copy. Separately, run the [offline test suite](testing.md) to check application compatibility before authorizing any live collection; the suite uses its own synthetic records, not your backup. No procedure here requires real model credentials or a spreadsheet write.

## Before any external spreadsheet write

- Check the destination against the dedicated spreadsheet you intend to update; the live export is not append-only.
- Run the dry-run CSV export first and check tab names, row counts and UTC freshness. Use a text-safe import for untrusted external text.
- Verify the credentials and sharing policy separately. The default does not make a sheet public and does not revoke an existing public link.
- After a partial write, review the destination state before retrying. Do not assume a request that timed out rolled back earlier writes.

## Troubleshooting
- Missing modules: install requirements in the active environment.
- Browser errors: install the Playwright Chromium binary.
- HTTP 429 or provider quota: respect source limits and reduce concurrency; avoid repeated retries that violate source policies.
- Empty jobs or news: check UTC publication dates and the strict 24-hour filter.
- Database URL error: use a `sqlite:///` URL.
- Export permission error: verify sheet ID and the service account's editor access.

Use only sources and data you are authorized to access, observe applicable source terms, and do not bypass access restrictions.
