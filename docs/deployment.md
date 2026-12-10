# Execution and deployment

SignalForge AI is a CLI and does not currently publish a web application. Run it on an authorized workstation or controlled Python worker. GitHub Actions validates code; it does not perform live collection, deploy a server, or publish a dataset.

1. Clone a reviewed commit and install dependencies as in [installation](../INSTALLATION.md).
2. Use a dedicated writable data directory and set DB_URL to a supported sqlite:/// URL.
3. Provide least-privilege credentials through protected environment configuration.
4. Run targeted tests and CSV-only export; inspect outputs before enabling a Sheet.
5. Schedule only authorized collection commands, prevent overlapping writers, and monitor quota and exit status.
6. Back up SQLite using a consistent backup procedure before upgrades; retain configuration separately.

For rollback, stop workers, check the last known good commit and test against a separate database copy. Avoid destructive database resets. The [scale design](architecture.md) is a future PostgreSQL/queue proposal. No live deployment or release is implied by this guide.

## Static project showcase

The site/ directory is a static portfolio page only. It contains no API keys, database, collected data or live pipeline functionality. Enable GitHub Pages with the GitHub Actions source in repository settings, then run the Deploy project showcase workflow. The intended URL is https://brajesh31-dev.github.io/SignalForge-AI/; verify it before marking deployment live.
