Sample cards for an [LLM gateway](https://balaji1202.github.io/systemsengineering.info/llm-gateway.html), with one answer written out:

- **Scale:** "Forty product teams now use the gateway, and peak traffic is ten times higher."
- **Failure:** "The primary model provider returns overload errors for two hours."
- **AI-specific:** "One team's agent loops and burns a week's budget in an afternoon."

*Answer to the failure card:* "Restating: our primary provider is unavailable for two hours. What breaks first is every caller's latency, as retries pile up, and then our own thread pools. Smallest change: the gateway stops retrying the failing provider after a short burst, opens a circuit breaker, and routes to the fallback provider for models we've mapped to an equivalent. Teams without a mapped fallback get a fast, clear error instead of a slow timeout. Longer term: per-team fallback policies, and running the eval suites against the fallback models regularly so we know their quality before we need them. The trade-off is different behavior and cost on the fallback; I'd verify the whole path with a monthly drill that forces the failover in staging."

The other answers follow the same shape. Writing them down once makes the spoken version much faster in a real round.
