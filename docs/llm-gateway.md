# LLM gateway

SignalForge AI uses structured source fields and deterministic rules first, then optional model inference for missing classification or summary fields. The provider chain is assembled from available environment configuration. Gemini is followed by configured Groq tiers, optional GitHub Models, and OpenRouter. Model names may change upstream; see [configuration](configuration.md).

~~~mermaid
flowchart TD
  Input[Structured input and excerpts] --> Cache{Content cache hit?}
  Cache -->|Yes| Result[Return cached result]
  Cache -->|No| Prepare[Estimate tokens and compress or split]
  Prepare --> Provider[Try available provider]
  Provider -->|Valid response| Result
  Provider -->|413| Smaller[Reduce input budget]
  Smaller --> Provider
  Provider -->|429 or unavailable| Fallback[Bounded retry or next provider]
  Fallback --> Provider
~~~

The diagram is conceptual: retry limits and circuit breaker state prevent endless retries. See src/llm/orchestrator.py for implementation. Batch pricing and news inputs use up to 15 items per request in the relevant crawler paths. Responses are parsed and validated; a missing or malformed result must not be presented as verified fact. Cache entries reflect the input and gateway behavior, not proof of accuracy.

## Live smoke testing

Run python scripts/llm_smoke.py only after configuring authorized keys. It makes real calls, tests fallback, and may consume provider quota. The default pytest suite uses test doubles and should not need live tokens. Review privacy and retention before sending source excerpts. Never send credentials or private records in prompts.
