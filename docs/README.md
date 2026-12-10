# GraphOne documentation library

GraphOne AI Signal Pipeline · Brajesh Kumar · [brajesh31-dev](https://github.com/brajesh31-dev)

Start with the [project README](../README.md), then select a guide according to the work you need to perform.

| Category | Guide | What it covers |
| --- | --- | --- |
| Getting started | [Installation](../INSTALLATION.md) | Local environments, Windows and POSIX commands |
| Getting started | [Configuration](configuration.md) | Keys, defaults, model overrides and safety |
| Engineering | [Pipeline](pipeline.md) | Actual SQLite pipeline, module boundaries and checkpoints |
| Engineering | [Architecture](architecture.md) | Proposed distributed scale design, distinct from current implementation |
| Engineering | [Architecture PDF](../architecture.pdf) | Original architecture artifact |
| Engineering | [Data schema](data-schema.md) | Record types, fields and synthetic example |
| Engineering | [LLM gateway](llm-gateway.md) | Provider routing and fallback |
| Operations | [Operations](OPERATIONS.md) | Collection, export and troubleshooting |
| Operations | [Deployment](deployment.md) | Local and controlled worker execution |
| Operations | [Maintenance](maintenance.md) | Change procedures and compatibility |
| Quality | [Testing](testing.md) | Test commands, CI matrix and limitations |
| Quality | [Troubleshooting](../TROUBLESHOOTING.md) | Diagnostic sequence and failure cases |
| Quality | [Accessibility](../ACCESSIBILITY.md) | CLI and documentation accessibility |
| Governance | [Security](../SECURITY.md) | Reporting and credential boundaries |
| Governance | [Privacy](../PRIVACY.md) | Data handling and external providers |
| Governance | [Contributing](../CONTRIBUTING.md) | Contribution process |
| Governance | [Code of conduct](../CODE_OF_CONDUCT.md) | Community expectations |
| Governance | [Support](../SUPPORT.md) | Help and reporting |
| Governance | [Disclaimer](../DISCLAIMER.md) | Data and benchmark limitations |
| Identity | [Authors](../AUTHORS.md) | Project attribution |
| Identity | [Maintainers](../MAINTAINERS.md) | Maintenance ownership |
| Identity | [Citation](../CITATION.cff) | Software citation metadata |
| Identity | [SEO](seo.md) | Identity, discoverability and repository metadata |
| Planning | [Roadmap](../ROADMAP.md) | Future engineering scope |
| Planning | [Handoff](../PROJECT_HANDOFF.md) | Operational transfer |
| Planning | [Publication](PUBLICATION.md) | Release gates |
| Planning | [Changelog](../CHANGELOG.md) | Documented changes |
| Help | [FAQ](../FAQ.md) | Common questions |

The retained PDF and PNG show the original proposed architecture, not a deployed distributed system. The current implementation is documented in [pipeline.md](pipeline.md).

## Documentation maintenance

Update the relevant guide and README together when a CLI, schema, or source contract changes. Use relative links for repository files, label synthetic examples, and distinguish live verification from mocked testing. See [maintenance](maintenance.md).
