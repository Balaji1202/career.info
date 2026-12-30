| Question | How the answer changes the code |
|---|---|
| Which failures should be retried? Rate limits, overload and timeouts, but not bad requests or auth errors? | A classification of errors into retryable and not. Retrying a 400 wastes time and money. |
| Does the API send a `Retry-After` header? | If yes, wait at least that long instead of using my own backoff. |
| How many attempts, and is there an overall deadline? | A max-attempts limit and a deadline check before each sleep, so the caller isn't kept waiting longer than its own timeout. |
| Are many callers retrying at once? | Add jitter to the backoff so they don't retry in lockstep and overload the API again. |
| Is the call safe to repeat? Could it have side effects, such as a tool call that issues a refund? | If not idempotent, send an idempotency key or don't retry automatically ([idempotency](https://balaji1202.github.io/aiengineering.info/idempotency.html)). |
| Is the response streamed? What if the stream fails halfway? | Retrying a half-finished stream means discarding partial output, or resuming if supported. |
| Synchronous or asynchronous? | Blocking sleeps versus scheduled retries; with virtual threads a blocking sleep is fine. |
| Should failures after the last attempt be thrown, or fall back to another model? | Either rethrow with the last cause, or hand off to a [fallback](https://balaji1202.github.io/aiengineering.info/fallbacks.html). |

You won't ask all eight in a real screen. Pick the four or five that most change the design, and state assumptions for the rest.
