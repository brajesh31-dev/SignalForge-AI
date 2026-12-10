# Pipeline and data flow

## Implemented execution

The CLI in src/pipeline.py creates a local Database, selects runners and executes verticals sequentially for the all command. Each crawler uses asynchronous fetching inside its own run. A failed vertical is logged and the process returns a nonzero status while attempting other selected verticals. Resources close at the end.

~~~mermaid
flowchart LR
  CLI[CLI and settings] --> C[Selected crawler]
  C --> F[Async fetch and retry]
  F --> N[Normalize source fields]
  N --> R[Resolve entities and dates as applicable]
  R --> L[Optional LLM gap fill]
  L --> D[(SQLite records and cache)]
  D --> E[Separate export command]
  E --> CSV[Local CSV]
  E --> S[Optional Google Sheets]
~~~

| Module | Responsibility |
| --- | --- |
| src/crawlers/base_crawler.py | Async transport, rate and retry policy |
| src/crawlers/startups.py | YC batch-oriented collection and AI classification |
| src/crawlers/papers.py | arXiv windows and repository enrichment |
| src/crawlers/products.py | Product Hunt collection and pricing |
| src/crawlers/product_directory.py | Directory label ingestion and dedup |
| src/crawlers/product_sites.py | Product website and pricing evidence |
| src/crawlers/jobs.py | ATS and remote-job sources |
| src/crawlers/news.py | RSS and HN news with enrichment |
| src/resolver/entity_resolver.py | Canonical names and decisions |
| src/freshness/ | UTC dates, canonical URLs, content dedup |
| src/llm/ | Provider orchestration, prompts, chunking and schemas |
| src/storage/ | Database, checkpoints and export |

## Checkpoints and failures

Checkpoint keys include startups:yc, papers:arxiv, products:ph and products:taaft. Resetting a checkpoint reopens collection progress without deleting historical records. Record upserts rely on dedup keys and content hashes. News dedup reconciles seen entries with stored records after interrupted runs. Review metrics after every run and compare with database contents, not merely process exit status.

The diagram in [architecture](architecture.md) describes the proposed distributed design; it is not the current local execution graph.
