# Repository engineering instructions

Keep SignalForge AI's functional contracts stable. Maintain Brajesh Kumar branding and canonical repository links; do not invent attribution or overwrite third-party notices. Keep recordType, schemaVersion, checkpoint keys and CLI options compatible unless an explicitly documented migration changes them.

- Add targeted tests for behavior changes; default tests should not use live credentials.
- Run python -m compileall -q src scripts tests and python -m pytest -q.
- Respect rate limits and access controls; never add credentials, production datasets or private logs.
- Keep implemented SQLite architecture distinct from proposed distributed infrastructure.
- Review documentation links and CLI examples after changes. Preserve historical benchmark provenance.
- Never claim a deployment, release or benchmark without supporting evidence.
