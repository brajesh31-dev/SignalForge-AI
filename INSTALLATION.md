# Installation

## Requirements

Python 3.11 or 3.12 (CI matrix), Git, a writable local data directory and network access only for live collection or integration tests. Chromium is required for browser-based fetching and rendering documentation. Python packages are declared in requirements.txt; minimum versions are not a reproducible lockfile.

## Windows PowerShell

~~~powershell
git clone https://github.com/brajesh31-dev/graphone-ai-signal-pipeline.git
cd graphone-ai-signal-pipeline
py -3.11 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m playwright install chromium
Copy-Item .env.example .env
.venv\Scripts\python.exe -m pytest -q
~~~

## Linux / macOS

~~~bash
git clone https://github.com/brajesh31-dev/graphone-ai-signal-pipeline.git
cd graphone-ai-signal-pipeline
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m playwright install chromium
cp .env.example .env
python -m pytest -q
~~~

On Linux, Playwright may need platform libraries; consult its official installation instructions. On Windows, using the explicit interpreter avoids changing the execution policy.

## First run

Use the same environment for each command. Run the CLI help, then an empty/local export before supplying any live credentials. A fresh database may produce headers without records; this verifies the local path rather than live collection.

~~~bash
python -m src.pipeline --help
python -m src.pipeline --vertical export --dry-run
~~~

Configure credentials only for the relevant integrations. See [configuration](docs/configuration.md), [operations](docs/OPERATIONS.md), and [troubleshooting](TROUBLESHOOTING.md). Never add the real .env or service-account JSON to Git.
