# Testing and compatibility

The Python CI workflow installs requirements, compiles src, scripts and tests, and runs pytest on Python 3.11 and 3.12 on Ubuntu. The repository includes 13 test modules named test_*.py. Local browser and live provider demos are separate checks.

~~~bash
python -m pip check
python -m compileall -q src scripts tests
python -m pytest -q
python -m pytest tests/test_dates.py tests/test_resolver.py -q
python -m pytest tests/test_orchestrator.py tests/test_export.py -q
~~~

| Area | Relevant tests |
| --- | --- |
| Transport and retry | test_base_crawler.py |
| Dates and freshness | test_dates.py |
| Export | test_export.py |
| Startup rules | test_is_ai.py, test_startups.py |
| Job and paper extraction | test_jobs.py, test_papers.py |
| News batching | test_news_batch.py |
| Product collection | test_products.py, test_product_directory.py |
| Provider fallback | test_orchestrator.py |
| Canonical entities | test_resolver.py |

Use the [CI workflow history](https://github.com/brajesh31-dev/graphone-ai-signal-pipeline/actions/workflows/ci.yml) as evidence for the specific commit. A green unit-test run does not establish live crawler availability, provider accuracy, browser compatibility on every OS, or production throughput. Use authorized credentials for separate smoke tests and do not upload real datasets as CI artifacts.
