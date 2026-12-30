# Project deep dives

A reviewer can tell almost at once whether you wrote the code in a pull request. Interviewers do the same with your projects. In a deep dive, they pick one project or one claim on your resume and keep asking "why?" until they reach the edge of your understanding. Everything you listed is fair game, down to the isolation level you chose and the size of your eval set.

When you're changing role or level, this round matters a lot. Your job titles may not show the depth the new role needs; your projects do. The deep dive is where the interviewer decides whether those projects are really yours and really understood.

## How the round goes

Most deep dives follow a similar arc:

1. **Overview:** "Tell me about this project."
2. **Design:** "Why did you build it this way?"
3. **Problems:** "What went wrong? What was the hardest bug?"
4. **Evidence:** "How do you know it works? How did you measure that?"
5. **Scale:** "What would you change at a hundred times the load?"
6. **A hypothetical failure:** "What happens if the process dies right here?"

The interviewer isn't trying to catch you out. They're measuring **depth, honesty and judgment**, and a small project understood deeply beats a large one understood vaguely.

## Prepare a one-page brief per project

For each of your two flagship projects ([Flagship repo](info:flagship-repo)), write one page with:

1. **Problem and constraints,** in two sentences.
2. **Architecture** you can draw in sixty seconds.
3. **Three decisions,** each with the alternative you rejected and why.
4. **The bug that taught you most,** and how you found it.
5. **Evidence:** the measured result and exactly how you measured it: data, hardware, load shape, percentile, eval set size.
6. **Limits:** what it doesn't handle, stated before anyone asks.
7. **What you'd change** with more time.

The brief draws on your [evidence file](info:evidence-file). If a number on your resume isn't in the brief with its method, either add the method or remove the number ([Defensible claims](info:defensible-claims)).

## Questions AI projects attract

For an AI project such as the returns agent from aiengineering.info, prepare answers to these in particular. They come up often because they separate people who've built a demo from people who've built a system:

- **"Why an agent rather than a workflow?"** Be ready to say which steps truly need the model to decide, and which are fixed ([Workflows vs agents](https://balaji1202.github.io/aiengineering.info/workflows-vs-agents.html)). "Honestly, most of it could be a workflow; the agent part is deciding whether the request fits the policy" is a strong answer when true.
- **"How do you know it works?"** How big is the eval set, where did the cases come from, how are they graded, and what's the pass rate? What does a failing case look like? ([Eval datasets](https://balaji1202.github.io/aiengineering.info/eval-datasets.html), [Graders](https://balaji1202.github.io/aiengineering.info/graders.html))
- **"What did your evals miss?"** Have a real example. Every eval set misses something.
- **"How did you check your LLM grader?"** Did you compare its verdicts with your own labels on a sample?
- **"What does a task cost, and how long does it take?"** Tokens and dollars per task, and p50 and p95 duration ([Cost](https://balaji1202.github.io/aiengineering.info/cost.html), [Latency](https://balaji1202.github.io/aiengineering.info/latency.html)).
- **"What stops a malicious email from triggering a refund?"** Tool design and permissions, not just a line in the prompt ([Prompt injection](https://balaji1202.github.io/aiengineering.info/prompt-injection.html)).
- **"What happens if it crashes after the refund but before the reply?"** Checkpoints and idempotency keys ([Checkpoints](https://balaji1202.github.io/aiengineering.info/checkpoints.html), [Idempotency](https://balaji1202.github.io/aiengineering.info/idempotency.html)).
- **"What would change with a different model?"** How you'd find out: rerun the evals, compare cost and latency ([Choosing a model](https://balaji1202.github.io/aiengineering.info/choosing-a-model.html)).

## The hypothetical failure drill

Interviewers like to break your design in their heads and ask what happens. Practice tracing failures through your own systems step by step, aloud:

- For a job service with leases: "A worker freezes for thirty seconds, its lease expires, another worker takes the job, then the first one wakes up. What happens?" (The fencing token rejects the stale worker's write; see [process pauses and fencing](https://balaji1202.github.io/systemsengineering.info/process-pauses-fencing.html).)
- For a service on Postgres: "The database fails over in the middle of a transaction." (The client sees an error, retries with an idempotency key, and the retry is safe.)
- For the returns agent: "The approval arrives after the customer has already canceled the return."
- For a RAG feature: "An article was updated an hour ago. What does the bot say?"

Trace each one: what state exists at that moment, what each component does next, what the user sees, and how you'd detect it.

## Honesty rules

- **Say "I didn't measure that"** instead of improvising a number. A made-up number that unravels in a follow-up costs you the whole round.
- **Say "I chose X partly because it was simplest"** if that's true. Simplicity is a legitimate engineering reason.
- **Be precise about help.** If a tutorial, a library, a collaborator or an AI assistant did part of the work, say which part. "I followed the checkpointing design from a course, then changed how approvals resume" is honest and still impressive.
- **When you don't know, reason aloud:** "I haven't tried that. I'd expect X because of Y, and I'd test it by Z." This often scores better than a memorized answer.

```warn header="Don't oversell scale"
If your load test ran on a laptop at 500 requests per second, say exactly that. Claiming production-scale experience you don't have is one of the most common ways career changers lose this round: one question about what happened at that scale exposes it.
```

## When they find a flaw

They often will; that's partly the point. Treat it as a design review, not an attack: "Good catch. I chose to accept that because the volume was low; at your scale I'd fix it by..." Defensiveness is a much stronger negative signal than the flaw itself.

## What goes wrong

- **A resume claim you can't reproduce or explain.**
- **"We" throughout,** hiding what you did. On a solo project, say "I".
- **Defensiveness** when a flaw is found.
- **Overselling** scale, users or results.
- **No limits stated,** so the interviewer finds them for you.

## Summary

- Deep dives measure depth, honesty and judgment by asking "why?" until they find your edge.
- Prepare a one-page brief per flagship project: problem, architecture, three decisions, a bug, evidence with method, limits, next steps.
- For AI projects, prepare agent-versus-workflow, eval design and blind spots, grader validation, cost and latency, injection, and crash recovery.
- Practice tracing hypothetical failures through your own design, aloud.
- Say what you didn't measure, attribute help precisely, and treat flaws as a design review.
