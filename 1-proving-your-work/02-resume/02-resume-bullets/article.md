# Resume bullets

A good commit message says what changed and why, in a line someone can scan in a log. A resume bullet is a commit message written for a hiring manager: one change you made, how, and what it did.

Bullets are most of a resume. This article shows how to write them from your [claims](info:defensible-claims), with patterns for each kind of work in the sibling tutorials.

## The formula

**Verb + what + how + measured result + scope.**

- Weak: "Worked on improving API performance."
- Strong: "Cut p99 latency of the order-list endpoint from [400] to [90] ms at [500] req/s by replacing an N+1 query pattern with a batched join, and added a query-count test to CI so it can't come back."

The strong version has a verb (cut), a what (the order-list endpoint's p99), a how (batched join instead of N+1), a result with its conditions ([400] to [90] ms at [500] req/s), and scope that shows judgment (the CI test).

Three tests for every bullet:

1. **Could someone ask "how?" and get an interesting answer?**
2. **Does it contain a number,** or a count, or a concrete outcome?
3. **Is it about what *you* did?**

A bullet that fails the first test describes a tool, not a decision. One that fails the second is a claim at level 3 of the proof ladder, at best. One that fails the third will fall apart when the interviewer asks about your part.

## From claim to bullet

Take the scheduler's row from the claims table and compress it. The claim has seven fields; the bullet keeps four: what you did, how, how you verified it, and the result.

```text
Claim
  Problem:   jobs lost or run twice when workers crashed or froze
  Did:       lease-based claiming with SKIP LOCKED, fencing tokens, idempotency keys
  Verified:  kill -9 and SIGSTOP tests; open-loop load test
  Result:    0 lost, 0 duplicated over [N] injected failures; p99 [X] ms at [R] req/s
  Limits:    single primary; at-least-once execution

Bullet
  Designed lease-based job claiming with fencing tokens on PostgreSQL
  (FOR UPDATE SKIP LOCKED); [N] injected worker crashes and freezes caused
  no lost jobs and no duplicated completions.
```

The limits don't go in the bullet; there isn't room. They go in your two-minute answer, which you'll prepare below.

## Patterns by theme

The examples below show the **shape** of a strong bullet for each kind of work in the sibling tutorials. The numbers in brackets are placeholders: replace each with one you measured and can reproduce.

**Reliability and correctness**

- "Designed lease-based job claiming with fencing tokens on PostgreSQL (`SKIP LOCKED`); [N] `kill -9` and process-freeze tests caused no lost jobs and no duplicated side effects."
- "Built a Raft-based replicated key-value store in Java with a history checker; randomized crash and partition testing over [N] runs found both bugs I had seeded and none in the final version."

**Performance**

- "Profiled a [report service] with JFR under open-loop load, found [80] percent of CPU in one comparator, and raised throughput [12.8]× (p99 [331 → 116] ms) with output verified byte for byte."
- "Eliminated an N+1 query pattern ([101] queries to [2]), cutting list-endpoint p99 from [X] to [Y] ms at [R] req/s; added query-count assertions to CI."

**Data and databases**

- "Reduced a [report] query from [seconds] to [milliseconds] by diagnosing a stale-statistics misestimate with `EXPLAIN (ANALYZE)` and adding a partial index ([6.8 MB → 16 KB])."
- "Implemented a double-entry ledger with idempotent transfers; a concurrent stress test of [N] transfers kept totals exact where a naive version drifted."

**Events and integration**

- "Replaced a dual write with a transactional outbox and idempotent consumers; [N] injected relay crashes lost no events and every event took effect once."

**Security**

- "Hardened JWT validation against `alg=none`, key confusion, and wrong-audience tokens, with a regression suite of [N] forged tokens."
- "Built a sandbox for untrusted code (namespaces, cgroups, read-only root, non-root, no network) and an attack suite of [10] hostile programs; every attack was contained."

**Observability and operations**

- "Instrumented a service with RED metrics, traces, and SLO burn-rate alerts; cut time-to-detect in a staged failure from [X] to [Y] minutes."
- "Built CI/CD to Kubernetes with canary releases and automatic rollback; deploy time from [X] to [Y] minutes."

**AI and retrieval**

- "Built an LLM ticket triage pipeline (TypeScript, Claude API) with a [24]-case eval set; failure analysis found a spec gap in the labeling guide that a prompt fix closed, raising category accuracy from [A] to [B]."
- "Built a returns agent with checkpoints, idempotent refunds, and manager approval above a refund threshold; evals in CI caught a prompt regression before merge."
- "Built hybrid retrieval (PostgreSQL full-text plus pgvector) with a [100]-question golden set and bootstrap confidence intervals; rejected [two] changes whose gains were within noise."

**Leadership and leverage**

- "Wrote the design document for [the orders query change], incorporated feedback from [three] teams, and rolled it out in stages with no incidents."
- "Introduced query-count tests in CI that [the checkout team] adopted."

```smart header="Fewer technologies than you'd think"
Notice how few technology names each bullet has: one or two, where they explain the how. The skills section is where the full list lives. A bullet stuffed with "Java, Spring Boot, PostgreSQL, Redis, Docker" is a skills list pretending to be an accomplishment.
```

## Patterns to avoid

- **Technologies as accomplishments.** "Used Kubernetes, Kafka, and Redis." What did you build with them, and what happened?
- **Passive voice.** "Was involved in the migration." Involved how?
- **Vague outcomes.** "Improved performance significantly."
- **Team results claimed as yours alone.** Use "led", "contributed to", or "paired on" accurately.
- **Absolutes without context.** "Handled 10,000 requests per second." On what hardware, for how long, at what latency?
- **The tutorial's description of itself.** "Built a durable task scheduler following systemsengineering.info." The reader wants what *you* measured, decided, or added.

```warn header="Side projects are not jobs"
Put the sibling-tutorial projects under Projects, never under Experience as if they were paid work. It's fine, and honest, to build them from a tutorial; what makes them yours is the testing, the measurements, and the decisions you made along the way. Those are what the bullets describe.
```

## Confidential work

At work you may not be allowed to publish internal numbers. Then:

- Use **relative** results: "cut p95 by [80] percent" instead of the absolute values.
- Generalize the system: "an order-listing API" instead of the internal service name.
- Ask your manager what you may say, if you're unsure.

For your own projects there's no such limit: use the real numbers and link the repository.

## Make every bullet defensible

For every bullet, prepare two answers:

- **The ten-second answer:** the problem, the idea, and the result.
- **The two-minute answer:** the alternatives you rejected, the failure you hit, how you verified the result, and what you'd do differently.

For the scheduler bullet, the ten-second answer is:

> Workers that crashed or froze could lose jobs or complete them twice. I gave each claim a lease and a fencing token, so a stale worker can't complete a job someone else now owns, and I tested it by killing and freezing workers under load.

The two-minute answer adds why `SKIP LOCKED` instead of advisory locks, a bug your tests found (for example, a frozen worker that woke up after its lease expired and still wrote its result), how the fencing check in the completion query fixed it, and the limit: execution is at-least-once, so handlers have to be idempotent.

If you can't give both answers, the bullet isn't ready. Fix your understanding or replace the bullet. You'll use these answers again in [project deep dives](info:project-deep-dives).

## Summary

- Formula: verb + what + how + measured result + scope.
- Test each bullet: an interesting "how?", a number, and your own part.
- Compress claims into bullets; the limits move to your spoken answer.
- Use one or two technology names per bullet, where they explain the how.
- Avoid technology lists, passive voice, vague outcomes, borrowed credit, and absolutes without context.
- For confidential work, use relative numbers and generic names.
- Prepare a ten-second and a two-minute answer for every bullet.
