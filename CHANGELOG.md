# Changelog

All project changes are documented here. Maintainer: Brajesh Kumar (brajesh31-dev).

## Unreleased

### Added
- Rebrand the project and repository as SignalForge AI; synchronize canonical repository links.
- Complete import of source modules, tests, configuration and original architecture assets.
- SignalForge AI branding banner, maintainer identity, citation metadata and CLI description.
- Expanded README, installation, configuration, architecture, pipeline, data schema, LLM, operations, testing, deployment, troubleshooting and governance documentation.
- GitHub issue and pull request templates, CODEOWNERS and Dependabot configuration.
- Python CI for versions 3.11 and 3.12.

### Changed
- Google Sheets public sharing is opt-in.
- Corrected product-directory checkpoint reset and validation of positive collection targets.
- Clarified SQLite-only implementation, 24-hour freshness semantics and historical benchmark provenance.
- Preserved original architecture PDF and PNG while distinguishing proposed distributed scale design from shipped code.

### Verification
- The initial complete-import CI run succeeded. Consult the live workflow for the status of subsequent commits.
- Live external source access, provider calls and Google Sheets writes have not been independently verified in this documentation update.

No release tag is implied by this changelog. Follow [publication](docs/PUBLICATION.md) before releasing.
