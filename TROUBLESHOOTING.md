# Troubleshooting

Start with the exact command, Python version, active environment, exit status and the first meaningful error in the logs. Never share keys or raw credential-bearing errors.

| Symptom | Likely cause | Action |
| --- | --- | --- |
| ModuleNotFoundError | Incorrect interpreter or missing dependencies | Run python -m pip install -r requirements.txt using the selected environment |
| Chromium executable missing | Browser binary not installed | Run python -m playwright install chromium; check system dependencies |
| HTTP 401 / 403 | Missing authorization or restricted source | Check access rights and tokens; stop if access is denied |
| HTTP 429 | Rate or quota limit | Respect Retry-After, lower concurrency, and wait for authorized quota |
| HTTP 413 | Model payload too large | Inspect chunking and provider limits; reduce payload size |
| No recent jobs/news | Old or missing date signals | Compare source timestamp with UTC now and inspect dedup status |
| Database is locked | Contending process or open writer | Stop other workers, check disk space and retry from a backup-safe state |
| Invalid DB_URL | Unsupported backend | Use sqlite:///data/pipeline.db |
| Google Sheets failure | Wrong sheet, credentials or access | Run CSV-only export first, then check editor access |
| Incomplete products | Missing pricing evidence or directory fields | Review source response and pricing provenance; don't invent missing values |

## Diagnostic sequence

~~~bash
python --version
python -m pip check
python -m src.pipeline --help
python -m pytest -q
python -m src.pipeline --vertical export --dry-run
~~~

Inspect logs for the failed vertical and use a small supported collection target when authorized. A zero exit code does not guarantee coverage of every external record. For persistent problems, follow [SUPPORT.md](SUPPORT.md).
