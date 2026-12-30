# Operations interviews

When a service misbehaves in production, someone has to find out why, quickly and calmly. Backend and AI roles often include a round built around that work: "The p99 latency doubled at 14:00. What do you do?" or "Tell me about an incident you handled."

These rounds test whether you have a **method**, not whether you can guess the cause. An interviewer would much rather watch you narrow a problem down calmly than hear a lucky guess. systemsengineering.info built the method in its performance and operations chapters; this article is about using it aloud.

## The method to say aloud

1. **Stabilize before you diagnose.** Is there a safe mitigation: roll back, turn off a feature flag, scale out, shed load, switch to a fallback model? Users come first; a rollback buys time to investigate calmly.
2. **Define the symptom precisely.** Which endpoint or feature, which percentile, since when, for what fraction of traffic, for which customers?
3. **Ask what changed.** Deploys, config, feature flags, prompt or model versions, traffic, dependencies, data growth, scheduled jobs.
4. **Use the signals in order.** Metrics first (rate, errors, duration), then traces to find the slow or failing hop, then logs for specific requests, then profiles if CPU or memory is involved.
5. **Form hypotheses and test the cheapest first.** Say the hypothesis before you look: "If it's the connection pool, I'd expect wait time on pool acquisition to rise at 14:00."
6. **Fix, verify, and write down what you learned,** including the guard that stops it happening again.

In a scenario round, the interviewer usually reveals data only when you ask for it. That's deliberate: they're watching which questions you ask, in which order.

## Hypotheses for "slow" and "erroring"

Keep a checklist in your head:

- **Saturation:** CPU, memory, garbage collection, threads, file descriptors, connection pool exhaustion.
- **Dependencies:** database lock waits, a query plan that changed, a cache miss storm, a slow downstream service, a model provider's latency.
- **Traffic:** a spike, a retry storm, one hot key or one noisy tenant.
- **Deploys and config:** a new code path, a changed timeout, a flag flip.
- **Data:** a table that grew past the point where the planner changed its plan.

For more depth, systemsengineering.info has [a performance investigation](https://balaji1202.github.io/systemsengineering.info/performance-investigation.html) and [incident case studies](https://balaji1202.github.io/systemsengineering.info/incident-case-studies.html) worth rereading before this round.

## AI incidents

AI features fail in a few ways classic services don't. Expect scenarios like these in an applied AI loop, and practice them with the same method:

| Scenario | Questions to ask first | Likely suspects |
|---|---|---|
| "Complaints about wrong answers doubled since Tuesday, no errors" | What changed Tuesday: prompt, model version, retrieval index, documents? Do the evals still pass? | A model or prompt change; stale or re-chunked documents; a new kind of question the eval set doesn't cover |
| "The model bill tripled overnight" | Which feature and tenant? Tokens per request or requests? | An agent looping on a failing tool; a prompt cache no longer hitting; a client retry storm; a bigger context per request |
| "Answers are slow, but our servers look idle" | Time to first token versus total time? Which model and region? | Provider latency or overload; longer outputs; sequential tool calls that could run in parallel |
| "The agent did something it shouldn't have" | Which tool call, with which arguments, triggered by what input? | Prompt injection in retrieved content or an email; a tool with too much permission; a missing approval step |

The "no errors" scenario is the one that catches people out. An AI feature can be fully up, with healthy dashboards, and still be wrong. Your answer should reach for traces of specific bad conversations and for the eval suite, and should end with adding the failing cases to the eval set ([Regression testing](https://balaji1202.github.io/aiengineering.info/regression-testing.html), [Tracing](https://balaji1202.github.io/aiengineering.info/tracing.html)).

## Questions about on-call and incidents

**"Tell me about an incident you handled."** Use a real story with five parts: what happened and how it was detected, your role, how you communicated, the root cause, and the follow-up that prevented it from happening again. If your incidents come from a different kind of system (a mobile release that crashed on launch, a nightly data load that silently skipped rows), they count: tell them with a systems lens, saying what the services did and what the logs showed. The story belongs in your [story bank](info:story-bank).

**"What makes a good alert?"** It's actionable, tied to user impact (for example an SLO burn rate rather than CPU usage), comes with a runbook, and pages a human only when a human must act now. For AI features, add quality signals that can be alerted on: escalation rate, thumbs-down rate, grader scores on sampled traffic. See [SLOs](https://balaji1202.github.io/systemsengineering.info/slos.html) and [runbooks and on-call](https://balaji1202.github.io/systemsengineering.info/runbooks-on-call.html).

**"How do you run a blameless postmortem?"** Facts and timeline, contributing factors (usually several), what went well, and action items with owners and dates. The question is "how did the system allow this?", not "who did this?".

```warn header="Don't invent war stories"
If you haven't run backend on-call, don't make up an incident. Use the failure drills and load tests you ran in the sibling guides, and say clearly that they were exercises: "I haven't been on call for a backend service. In a failure drill I ran, I killed the database primary under load, and here's what I saw and changed." An honest exercise beats a fake incident, which rarely survives two follow-up questions.
```

## What goes wrong

- **Naming a cause immediately** without checking anything.
- **Diagnosing for twenty minutes** while the rollback was one command away.
- **Forgetting communication:** whoever leads an incident updates stakeholders regularly, even when there's nothing new.
- **Treating "no errors" as "no problem"** in an AI scenario.
- **Inventing incidents.**

## Summary

- Operations rounds test method: stabilize, define the symptom, ask what changed, use metrics then traces then logs, test the cheapest hypothesis, fix and guard.
- Keep a checklist of suspects: saturation, dependencies, traffic, deploys and config, data.
- AI incidents add quality regressions with no errors, cost spikes, provider latency and unwanted agent actions.
- Prepare a five-part incident story, a definition of a good alert, and how you run a blameless postmortem.
- If you lack real incidents, use drills and say they were drills.
