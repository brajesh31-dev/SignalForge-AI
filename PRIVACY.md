# Privacy and data handling

SignalForge AI, maintained by Brajesh Kumar, is a local-first ingestion program, not a hosted user account service. Operators choose the data sources, providers and export destinations.

| Boundary | Data and controls |
| --- | --- |
| Local SQLite | Collected source records, checkpoint state and model-response cache; protect database and backups with appropriate access permissions. |
| External sources | Requests disclose ordinary network metadata to upstream services; follow their terms and authorized access boundaries. |
| LLM providers | Selected article or product excerpts and classification prompts may be sent to configured providers; review provider retention and data-processing terms. |
| CSV and Sheets | Exports can contain company names, paper authors, job and article information; restrict access and review source rights. |
| Logs | Operational errors can reveal URLs and response details; redact before sharing. |

Google Sheets link sharing defaults to off. Changing that flag does not revoke previous sharing; inspect the spreadsheet's access settings separately. Avoid collecting sensitive personal data, minimize retention, and delete obsolete local records and copies according to your obligations. The project does not assert compliance with any specific privacy framework. See [SECURITY.md](SECURITY.md) and [operations](docs/OPERATIONS.md).
