# Roadmap

This is a proposed roadmap, not a release commitment. Maintained by Brajesh Kumar.

| Track | Existing baseline | Future work and acceptance criteria |
| --- | --- | --- |
| Reliability | Retries, checkpoints, model fallback | Add source-contract fixtures and interruption/recovery tests; verify repeatable results |
| Data quality | Pydantic models, UTC and dedup | Add provenance and quality dashboards; document false-match rates |
| Storage | SQLite | Implement and test PostgreSQL migrations and parity; no distributed backend claimed today |
| Scale | Local asynchronous workers | Prototype durable queues and distributed claims; load-test with authorized or synthetic data |
| Security | Private-by-default sheet sharing | Harden URL and export boundaries, review dependencies and credential handling |
| Distribution | Source checkout and CI | Versioned releases after evidence, dependency review and release checklist |

See [architecture](docs/architecture.md) for the proposed scale design and [publication](docs/PUBLICATION.md) for release gates.
