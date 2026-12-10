# Configuration reference

Settings are loaded from the process environment and local .env via src/config.py. The following values are configuration, not secrets to commit.

| Variable | Default / behavior |
| --- | --- |
| GEMINI_API_KEY | Empty; enables Gemini |
| GROQ_API_KEY | Empty; enables Groq tiers |
| OPENROUTER_API_KEY | Empty; enables OpenRouter |
| PRODUCT_HUNT_TOKEN | Empty; PRODUCTHUNT_TOKEN takes precedence when set |
| GITHUB_TOKEN | Empty; GitHub lookup and optional Models integration |
| GOOGLE_APPLICATION_CREDENTIALS | Path to service-account JSON; takes precedence over GOOGLE_SERVICE_ACCOUNT_JSON |
| GOOGLE_SHEET_ID | Empty; required for live Sheets export |
| DB_URL | sqlite:///data/pipeline.db |
| CONCURRENCY | 16 |
| PER_DOMAIN_RPS | 4 |
| EXPORT_MAKE_PUBLIC | 0; set 1 only for intentional public link sharing |
| EXPORT_DRY_RUN | 0; 1 skips the remote Sheet write |
| GITHUB_MODELS | 0; 1 enables optional GitHub Models when token exists |
| GEMINI_MODEL | gemini-2.5-flash |
| GROQ_MODEL | openai/gpt-oss-120b |
| GROQ_SMALL_MODEL | openai/gpt-oss-20b; empty disables small-model tier |
| GITHUB_MODEL | openai/gpt-4.1-mini |
| OPENROUTER_MODEL | deepseek/deepseek-chat |

Provider model identifiers are code defaults, not a promise of present availability. Check your provider access and quota before a live run. Invalid integer text falls back to defaults; choose sensible positive concurrency and rates. Use separate databases and sheets for development and production. Do not copy credential values into example files or documentation.
