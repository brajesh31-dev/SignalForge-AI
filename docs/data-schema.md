# Data contracts

The Pydantic models in src/models.py define schemaVersion 1.0. A standard record contains schemaVersion, recordType, collectedAt, source (name and URL), and content. Source publication time and local collection time are different fields.

| Record type | Core content fields |
| --- | --- |
| STARTUP | entityName, data (employeeCount and permitted additional attributes) |
| PRODUCT | startupName, pricingModel (FREE, FREEMIUM, PAID, ENTERPRISE or null) and additional fields |
| RESEARCH_PAPER | title, authors, paper_url, github_url, github_stars, published_date |
| JOB | company, date, is_remote, role_family and additional fields |
| NEWS | title, url, source, published_date, full_text, summary, entities |
| ENTITY_LOG | Mapping decisions emitted by the resolver; operational payload rather than one of the five Pydantic record classes |

## Example record

~~~json
{
  "schemaVersion": "1.0",
  "recordType": "PRODUCT",
  "collectedAt": "2026-01-01T12:00:00Z",
  "source": {"name": "Example", "url": "https://example.com/"},
  "content": {"startupName": "Example Studio", "pricingModel": null}
}
~~~

The example is synthetic. Unknown values must remain unknown, not be converted into invented facts. Export columns are flattened from record paths and include record_json, subject to exporter size handling. Inspect src/storage/export_sheets.py for exact current column definitions. Preserve field names when extending the schema; introduce explicit migrations when breaking compatibility. Validate timestamp freshness separately from schema shape.
