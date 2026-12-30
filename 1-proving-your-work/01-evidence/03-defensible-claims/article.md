# Defensible claims

Before you present a performance win at work, you gather the numbers: the baseline, the change, the result. You know that "it feels faster" gets a shrug and "p95 went from 1.4 s to 280 ms on the same dashboard" gets a nod.

A career claim works the same way. It's a short statement that survives a skeptical question. The [evidence file](info:evidence-file) is your raw record; this article turns it into a handful of claims you can put on a resume and defend in an interview.

## The proof ladder

Not all evidence is equally strong. From weakest to strongest, here are the ways you can back up "I can do X":

1. **Claimed.** "Experienced with PostgreSQL." Anyone can write this.
2. **Studied.** "Completed a course on distributed systems." Shows interest.
3. **Built.** "Wrote a Raft key-value store in Java." Shows capability.
4. **Built and measured.** "...and tested it with random crashes and partitions; no acknowledged write was lost in [N] runs." Shows rigor.
5. **Shipped to real use.** "Rolled out behind a flag to all traffic; no incidents in [three] months." Shows judgment under real constraints.
6. **Taught or reviewed.** "Wrote the design document the team adopted, presented it, and reviewed three others." Shows leverage.

Lead with claims at levels 4 to 6. Level 4 is within reach for almost everything you built in the sibling tutorials, because each project has a test or experiment that measures something. Level 5 usually needs your job: a fix you shipped to real users. Level 6 comes from design documents, reviews, and talks.

```smart header="Levels 1 and 2 still have a place"
"Studied" isn't worthless. It belongs in an interview answer about how you learn, not in a headline claim. And "claimed" is fine in a skills list, as long as there's a stronger claim somewhere that backs it up.
```

## The claims table

For each major piece of work, write one row in `career/claims.md`. Here's a row for the durable task scheduler:

| Field | Example |
|---|---|
| Project | Durable task scheduler ([capstone](https://balaji1202.github.io/systemsengineering.info/capstone-rfc.html)) |
| Problem | Jobs were lost or run twice when workers crashed or froze |
| What I did | Lease-based claiming with `FOR UPDATE SKIP LOCKED`, fencing tokens on completion, idempotent submission keys |
| How I verified | `kill -9` and `SIGSTOP` tests against running workers; an open-loop load test |
| Result | [0] lost jobs and [0] duplicated completions over [N] injected failures; p99 submit [X] ms at [R] req/s |
| Evidence link | `tests/CrashTest.java`, `docs/chaos-run.txt`, `docs/performance.md` |
| Limits | Single PostgreSQL primary; one machine; handlers must be idempotent because execution is at-least-once |

Every field matters, but two make the difference.

**How I verified** is what moves a claim from level 3 to level 4. Without it, "crash-safe" is an adjective.

**Limits** isn't a weakness. It's credibility. A claim with stated limits is believed; a claim without them invites the interviewer to find them for you. Compare:

- "Built a crash-safe job scheduler."
- "Built a job scheduler with no lost or duplicated completions across [N] injected crashes. Execution is at-least-once, so handlers must be idempotent. Tested on a single PostgreSQL primary."

The second is longer and more modest, and much more convincing. It also tells the interviewer you know what "exactly-once" would really take.

## What counts as a good number

A good number is:

- **Measured by you, reproducibly.** There's a script in the repository that prints it.
- **Stated with context.** The load, the data size, the machine, the percentile.
- **A ratio or a change, where it can be.** "p99 [331 → 116] ms on the same machine and load" or "[12.8]× throughput" travels better than an absolute number that depends on your laptop. "0 duplicates across [1,000] injected crashes" is a count that means the same thing anywhere.
- **Bigger than the noise.** A 5 percent gain with 15 percent run-to-run spread isn't a claim. Run the experiment several times and look at the spread before you believe a difference.

```warn header="Absolutes without context"
"Handles 10,000 requests per second" invites three questions at once: on what hardware, for how long, and with what latency? If you can't answer all three, change the claim to something you can, or leave the number out.
```

The AI projects need the same care. "[87] percent category accuracy" on a [24]-case eval set has a wide margin of error: one case is about 4 points. Say how big the set is, and prefer claims about what you found and fixed ("the eval exposed a spec gap: wrong-item deliveries were being sent to returns") over a single accuracy figure.

## Rank your claims

You'll probably have ten or more rows. You need six to eight for the resume. Score each row from 1 to 5 on three axes:

- **Relevance** to the roles you want. A platform team cares about the scheduler and the operations work; an AI product team cares about the returns agent and its evals.
- **Strength** on the proof ladder.
- **Distinctiveness**: how few candidates could say it. "Built a REST API" is common. "Seeded bugs into my Raft implementation to check that my fault injection could find them" is not.

Add the scores, sort, and keep the top six to eight for the resume. The rest aren't wasted: they live in the portfolio and in your interview stories.

| Claim | Relevance | Strength | Distinctiveness | Total |
|---|---|---|---|---|
| Scheduler: no lost or duplicated jobs under injected crashes | 5 | 4 | 4 | 13 |
| Raft KV store: fault injection that found seeded bugs | 4 | 4 | 5 | 13 |
| Work: orders endpoint p95 fix, shipped behind a flag | 5 | 5 | 3 | 13 |
| Returns agent: evals in CI caught a regression | 5 | 4 | 4 | 13 |
| Ledger: exact totals under concurrent transfers | 4 | 4 | 3 | 11 |
| Built REST endpoints with Spring Boot | 3 | 3 | 1 | 7 |

The scores are your judgment, and that's fine. The point is to make the choice deliberately and for a specific target, not to find the true answer. Rescore when the target changes.

## Find the gaps

Now read the table as an interviewer would. Where is a claim stronger than its evidence? Where would one question expose you?

List three gaps. For each, either plan how to close it in the next two weeks (rerun the experiment, write the missing test, get a review) or **narrow the claim** until the evidence covers it. It's far better to narrow a claim than to be caught on it.

## Prepare the follow-ups

A claim isn't ready until you've answered the questions it invites. For each of your top claims, write down the two toughest follow-up questions and your answers. Typical ones:

- How did you measure that? What were the conditions?
- What would break it?
- What did you try first that didn't work?
- What would you do differently?
- Was that you, or the team?

If you can't answer them now, at your desk, you won't answer them under pressure. The interview articles return to this in [project deep dives](info:project-deep-dives).

## Summary

- A claim is a short statement that survives a skeptical question.
- The proof ladder: claimed, studied, built, built and measured, shipped, taught. Lead with levels 4 to 6.
- Each claim records the problem, what you did, how you verified it, the result, links, and its limits. Limits make claims believable.
- Good numbers are yours, reproducible, in context, preferably relative, and bigger than the noise.
- Rank claims by relevance, strength, and distinctiveness; keep six to eight for the resume.
- Find the gaps, and close them or narrow the claim. Prepare the two hardest follow-ups for each top claim.
