# The system design round

systemsengineering.info teaches how to design systems: [the design conversation](https://balaji1202.github.io/systemsengineering.info/design-conversation.html), [estimation](https://balaji1202.github.io/systemsengineering.info/estimation.html), and eighteen worked designs. The interview adds two constraints: about forty-five minutes, and an observer who is scoring your **process**, not just your final diagram. It's closer to running a design review than to producing the right answer. Treat the interviewer as a reviewer challenging your design document.

This article is about executing the round: pacing, the behaviors that score, how AI design rounds differ, and how to prepare a set of designs so you can draw on them under pressure. The designs themselves live in systemsengineering.info; this article links to them rather than repeating them.

## A pacing plan for forty-five minutes

![Pacing for a forty-five-minute design round](system-design-round-pacing.svg)

- **0 to 5: requirements.** Users, the main use cases, scale, what's out of scope, and the non-functional requirements (latency, availability, consistency, cost). Write them where the interviewer can see them.
- **5 to 10: estimates.** Requests per second, storage, bandwidth, and for AI systems tokens per request and cost per request. Show the arithmetic and state your assumptions ([Estimation](https://balaji1202.github.io/systemsengineering.info/estimation.html)).
- **10 to 20: high-level design.** Clients, API, services, data stores, queues. Trace the main read and write paths through it.
- **20 to 35: deep dive** on the one or two hardest parts: usually the data model, consistency, a scaling bottleneck or a failure case. *Let the interviewer steer here*: they know what they want to assess.
- **35 to 45: failure modes, monitoring, trade-offs** and what you'd do next.

Say the plan out loud at the start ("I'll spend about five minutes on requirements, then estimate, then sketch, and leave time for failures"), and keep a clock visible. Running out of time before failure modes is one of the most common ways to lose a design round that was going well.

## Behaviors that score

- **You drive.** You state the plan, move between phases, and check in: "Does this cover what you had in mind, or should I go deeper on storage?"
- **You name trade-offs.** "I'm choosing a cache in front of Postgres over a separate key-value store because reads outnumber writes about a hundred to one; the cost is stale reads for up to a minute."
- **You use numbers to decide, not to decorate.** An estimate that ends in a number and no decision was wasted time.
- **You raise failures before you're asked:** duplicates, hot keys, thundering herds, partial failure, retries, a slow dependency.
- **You accept hints gracefully** and adjust: a hint is the interviewer helping you spend time on what they score.
- **You stay consistent.** If you said delivery is at-least-once, the design must handle duplicates.

## AI design rounds

When a model is a component, interviewers expect everything above plus a set of questions specific to AI systems. Expect at least some of these, and raise them yourself if they don't:

| Dimension | What they want to hear | Read |
|---|---|---|
| Quality | How you'll know it works: a labeled eval set, graders, a pass bar, and evals on every change | [First eval](https://balaji1202.github.io/aiengineering.info/first-eval.html), [graders](https://balaji1202.github.io/aiengineering.info/graders.html), [regression testing](https://balaji1202.github.io/aiengineering.info/regression-testing.html) |
| Retrieval | Chunking, hybrid search, reranking, permissions on documents | [RAG](https://balaji1202.github.io/aiengineering.info/rag.html), [retrieval and reranking](https://balaji1202.github.io/aiengineering.info/retrieval-reranking.html) |
| Cost | Tokens per request times requests, model choice per step, caching | [Cost](https://balaji1202.github.io/aiengineering.info/cost.html), [prompt caching](https://balaji1202.github.io/aiengineering.info/prompt-caching.html) |
| Latency | Time to first token, streaming to the client, parallel tool calls | [Latency](https://balaji1202.github.io/aiengineering.info/latency.html) |
| Reliability | Provider errors, timeouts, fallbacks to another model, degraded modes | [Fallbacks](https://balaji1202.github.io/aiengineering.info/fallbacks.html), [timeouts and partial failure](https://balaji1202.github.io/aiengineering.info/timeouts-partial-failure.html) |
| Safety | Prompt injection, least-privilege tools, data leakage between tenants | [Prompt injection](https://balaji1202.github.io/aiengineering.info/prompt-injection.html), [least privilege](https://balaji1202.github.io/aiengineering.info/least-privilege.html), [data leakage](https://balaji1202.github.io/aiengineering.info/data-leakage.html) |
| Actions | Idempotent side effects, approvals for risky actions, escalation to humans | [Idempotency](https://balaji1202.github.io/aiengineering.info/idempotency.html), [approvals](https://balaji1202.github.io/aiengineering.info/approvals.html), [escalation](https://balaji1202.github.io/aiengineering.info/escalation.html) |
| Observability | Traces of every model and tool call, cost and quality per feature | [Tracing](https://balaji1202.github.io/aiengineering.info/tracing.html) |

Two extra phases fit naturally into the pacing plan. In the requirements phase, ask what "good" means: "What's an acceptable answer? Who decides? Is a wrong answer worse than no answer?" In the estimates phase, add tokens: "About 2,000 input tokens and 300 output tokens per question, at 50 questions per second at peak, so the model bill is the main cost and caching the system prompt matters."

Also be ready to argue for the simplest thing that works. "Does this need an agent at all, or is it a fixed workflow with one model call?" is a question strong candidates ask themselves out loud ([Workflows vs agents](https://balaji1202.github.io/aiengineering.info/workflows-vs-agents.html)).

### "How would you make this agent reliable?"

This question, or a variant, comes up in many AI design rounds. A structured answer covers the layers from the inside out:

1. **Bound what it can do.** Give it only the tools it needs, each with the narrowest permissions; risky actions are separate tools with their own checks ([Least privilege](https://balaji1202.github.io/aiengineering.info/least-privilege.html), [Designing good tools](https://balaji1202.github.io/aiengineering.info/tool-design.html)).
2. **Make side effects safe to repeat.** Every action that changes the world carries an idempotency key, so a retry or a resumed run doesn't refund twice ([Idempotency](https://balaji1202.github.io/aiengineering.info/idempotency.html)).
3. **Make progress durable.** Checkpoint state after each step so a crash resumes instead of restarting ([Checkpoints](https://balaji1202.github.io/aiengineering.info/checkpoints.html)).
4. **Stop it.** Step limits, token budgets and timeouts, so a confused agent can't loop forever ([Stopping conditions](https://balaji1202.github.io/aiengineering.info/stopping-conditions.html)).
5. **Put humans where the risk is.** Approvals above a threshold; escalation when the agent is unsure ([Approvals](https://balaji1202.github.io/aiengineering.info/approvals.html), [Escalation](https://balaji1202.github.io/aiengineering.info/escalation.html)).
6. **Defend the inputs.** Treat retrieved documents and user content as data, never as instructions ([Prompt injection](https://balaji1202.github.io/aiengineering.info/prompt-injection.html)).
7. **Measure it.** An eval set of real cases, run on every prompt or model change, plus production traces and sampling ([Regression testing](https://balaji1202.github.io/aiengineering.info/regression-testing.html), [Tracing](https://balaji1202.github.io/aiengineering.info/tracing.html)).

Lead with the layer that matters most for the system in front of you. For an agent that issues refunds, that's 1, 2 and 5; for a research agent that only reads, it's 4 and 7. Answering in that order, rather than reciting all seven, shows judgment.

## Practice prompts

Prepare by working through the designs in systemsengineering.info, aloud and timed. The classic ones:
[URL shortener](https://balaji1202.github.io/systemsengineering.info/url-shortener.html),
[rate limiter](https://balaji1202.github.io/systemsengineering.info/rate-limiter-service.html),
[news feed](https://balaji1202.github.io/systemsengineering.info/news-feed.html),
[chat](https://balaji1202.github.io/systemsengineering.info/chat.html),
[notifications](https://balaji1202.github.io/systemsengineering.info/notifications.html),
[typeahead](https://balaji1202.github.io/systemsengineering.info/typeahead.html),
[payments](https://balaji1202.github.io/systemsengineering.info/payments.html),
[IDs, counters and leaderboards](https://balaji1202.github.io/systemsengineering.info/ids-counters-leaderboards.html) and
[metrics pipeline](https://balaji1202.github.io/systemsengineering.info/metrics-pipeline.html), plus three optional deep dives:
[file sync](https://balaji1202.github.io/systemsengineering.info/file-sync.html),
[web crawler](https://balaji1202.github.io/systemsengineering.info/web-crawler.html) and
[nearby search](https://balaji1202.github.io/systemsengineering.info/nearby-search.html).

The AI ones, which matter most for applied AI roles:
[AI assistant platform](https://balaji1202.github.io/systemsengineering.info/ai-assistant-platform.html),
[RAG support bot](https://balaji1202.github.io/systemsengineering.info/rag-support-bot.html),
[action agent](https://balaji1202.github.io/systemsengineering.info/action-agent.html),
[document search](https://balaji1202.github.io/systemsengineering.info/document-search.html),
[LLM gateway](https://balaji1202.github.io/systemsengineering.info/llm-gateway.html) and
[eval platform](https://balaji1202.github.io/systemsengineering.info/eval-platform.html).

For each one you practice, write a **one-page prep sheet**: requirements, the key numbers, a diagram you can draw in two minutes, the data model, the hardest part and how you'd handle it, and the main failure modes. The sheets are what you reread the evening before an onsite.

```smart header="Numbers are rough, and that's fine"
Interviewers care about the reasoning and the order of magnitude, not the exact figure. "About 50 questions per second at peak, so a few thousand concurrent streams" is a useful estimate. Spending three minutes getting it to two significant figures is not.
```

## Design for real clients

Real clients retry on timeout, paginate, cache, go offline, show partial results and stream text as it arrives. Design for that behavior, and say so. "The client retries on timeout, so the write endpoint needs an idempotency key" or "We'll stream tokens to the browser so time to first token is what users feel, not total time" are senior observations that candidates who look only at the server often skip.

## What goes wrong

- **Boxes before requirements.**
- **A design with no data model.**
- **Buzzword stacking:** Kafka, Redis, Kubernetes and a vector database, with no reason for any of them.
- **An AI design with no evals.** If you can't say how you'd know it works, the rest doesn't matter much.
- **An agent where a workflow would do.**
- **Running out of time** before failure modes.

## Summary

- The design round scores your process: requirements, estimates, structure, trade-offs, failure thinking, and how you take feedback.
- Pace it: requirements 5 minutes, estimates 5, high-level 10, deep dive 15, failures and trade-offs 10. Say the plan and keep a clock.
- In AI design rounds, cover quality and evals, retrieval, cost, latency, reliability, safety, actions and observability.
- Answer "how would you make this agent reliable?" in layers, leading with the ones that matter for that system.
- Practice the eighteen designs in systemsengineering.info aloud and timed, with a one-page prep sheet for each.
- Design for real client behavior: retries, streaming, pagination and offline.
