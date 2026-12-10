# Contributing to GraphOne

Thank you for contributing to GraphOne AI Signal Pipeline, maintained by [Brajesh Kumar](https://github.com/brajesh31-dev). Read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and [SECURITY.md](SECURITY.md) first.

## Development workflow

1. Clone the repository and prepare an isolated environment using [INSTALLATION.md](INSTALLATION.md).
2. Create a focused branch for the change.
3. Preserve CLI, schemaVersion and checkpoint contracts unless an explicit migration is proposed.
4. Use synthetic fixtures for source responses; do not require production keys for automated tests.
5. Update relevant documentation and the changelog.
6. Run the checks below, then open a pull request using the provided template.

~~~bash
python -m pip check
python -m compileall -q src scripts tests
python -m pytest -q
~~~

## Contribution review

| Change | Required review |
| --- | --- |
| Crawler | Source authorization, parser fixtures, rate limits, pagination and checkpoints |
| LLM provider | Bounded retries, fallback, malformed responses and privacy |
| Schema | Backwards compatibility and export consumers |
| Storage | Dedup invariants, backup and migration impact |
| Documentation | Accurate examples, paths, attribution and limitations |
| Workflow | Least privilege, safe triggers and reproducible tests |

Use meaningful commits and redact sensitive data. Do not include real datasets, API keys, service-account JSON, .env or local databases. Respect applicable third-party rights. Contributions to project-owned software are under the [MIT license](LICENSE). Preserve any applicable existing notices.

See [maintenance](docs/maintenance.md) and [testing](docs/testing.md). For vulnerabilities use the private reporting route rather than an ordinary issue.
