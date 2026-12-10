# Maintenance guide

## Change a crawler

Inspect its upstream contract, reproduce with a permitted fixture, preserve the public record schema, and add parser tests for missing fields and pagination. Verify checkpoint continuity and rate handling. Run targeted and full tests, then do a limited authorized smoke run. Do not attempt to circumvent access restrictions.

## Change a provider

Review default model, token budget, credentials, retry behavior and output validation. Add mocked 413/429, unavailable and malformed-response cases. Check the impact on cache keys and data privacy. Live smoke tests are opt-in.

## Change an export field

Review consumers of the flattened table and record_json. Preserve required headers or document the migration. Test stale news/job filtering and public-sharing defaults. Run against an isolated spreadsheet only when authorized.

## Update documentation

Use stable relative links, update README and the relevant guide together, and regenerate architecture assets only when the architecture source changes. The PDF builder requires Playwright Chromium and a pinned Mermaid CDN script. Review output before publication. Do not overwrite historical benchmark provenance.
