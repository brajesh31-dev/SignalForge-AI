# Project handoff

| Item | Current contract |
| --- | --- |
| Owner / maintainer | Brajesh Kumar (brajesh31-dev) |
| Default branch | main |
| Execution | python -m src.pipeline --vertical ... |
| Dependencies | requirements.txt; Python 3.11 and 3.12 CI |
| Storage | Local SQLite; default data/pipeline.db |
| Secrets | Local .env and Google credential file; not versioned |
| Artifacts | data/export CSVs, architecture PDF and PNG |
| Automation | Python CI in .github/workflows/ci.yml |

## Handoff sequence

1. Clone the repository and follow [installation](INSTALLATION.md).
2. Run tests and an isolated CSV export; record the commit and CI link.
3. Configure authorized providers and sources separately from the repository.
4. Back up the database before changes; inspect output and privacy settings.
5. Verify source contracts and live integrations with non-production credentials.
6. Follow [publication](docs/PUBLICATION.md) before creating a release.

No hosted endpoint, production spreadsheet or automated publishing credential is required for the local handoff.
