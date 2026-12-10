# Security policy

GraphOne AI Signal Pipeline — maintained by [Brajesh Kumar](https://github.com/brajesh31-dev).

## Supported versions

The main branch is the active development line. No long-term support commitment or published version is implied. Check repository releases and the changelog before deploying.

## Reporting a vulnerability

Use a private GitHub security advisory when available, or contact the maintainer privately through the verified profile or portfolio. Do not post secrets, exploitable reproduction payloads or real private records in public issues. Include the affected commit, dependency versions, impact, a minimal safe reproduction and any mitigation. No guaranteed response SLA is stated.

## Threat boundaries

| Boundary | Operator responsibility |
| --- | --- |
| Credentials | Keep tokens and service-account files outside Git; rotate exposed credentials |
| External HTTP | Use authorized sources, respect access controls and review redirects and URL handling |
| LLM input | Treat source text as untrusted; minimize sensitive fields and validate outputs |
| Database | Restrict local permissions, coordinate writers and back up before upgrades |
| CSV | Review untrusted cells before opening in formula-capable applications |
| Sheets | Use least-privilege service accounts, a dedicated sheet and explicit sharing |
| CI | Keep validation read-only, without production credentials or datasets |

The project is not a fully audited or hardened internet-facing service. Review dependencies, access restrictions, output handling and deployment risk before using it with sensitive data.

See [PRIVACY.md](PRIVACY.md) and [operations](docs/OPERATIONS.md).
