# The portfolio

A screenshot of a job scheduler shows nothing. What makes systems work convincing is watching it survive a killed worker or a load test. So a portfolio of systems work is a **repository a stranger can clone, run with one command, and verify**. Its purpose is to turn "I did this" into "you can check".

Your resume makes claims. The portfolio is where a skeptical reader goes to see whether they're true. This article covers what to put in it and what makes a repository credible. [The next one](info:flagship-repo) polishes the most important repository in detail.

## Choose what goes in

Pick **three projects at most**, chosen for depth and variety, and for the roles you're targeting.

1. **The durable task scheduler** from systemsengineering.info's [capstone](https://balaji1202.github.io/systemsengineering.info/capstone-rfc.html). It covers more ground than anything else you've built: an API, a PostgreSQL-backed queue, leases and fencing, containers, observability, and a load test. It's your flagship.
2. **A distributed-systems piece:** the [Raft key-value store](https://balaji1202.github.io/systemsengineering.info/raft-kv-store.html) with its fault injection and a table of what each safety rule protects, if you built it (it's an optional deep dive in systemsengineering.info). If you didn't, the [outbox pipeline](https://balaji1202.github.io/systemsengineering.info/outbox.html) fills this slot well.
3. **One more that matches your target:**
   - AI product or platform teams: the [returns agent](https://balaji1202.github.io/aiengineering.info/agent-ship.html), with its evals in CI, approvals, and idempotent tool calls.
   - Data and integration teams: the [outbox pipeline](https://balaji1202.github.io/systemsengineering.info/outbox.html).
   - Platform and security teams: the [sandbox runner](https://balaji1202.github.io/systemsengineering.info/sandbox-runner.html) and its attack suite.
   - Performance-minded teams: the [performance investigation](https://balaji1202.github.io/systemsengineering.info/performance-investigation.html).

Three polished repositories beat fifteen half-finished ones. A reviewer who opens your GitHub profile and sees thirty repositories, most of them tutorial clones or abandoned experiments, has to guess which ones matter, and may guess wrong. Pin the three you want seen, and archive or make private the ones you don't.

```smart header="Tutorial projects are fine"
You might worry that projects from a tutorial don't count. They count when they show what you did beyond the instructions: your tests, your measurements, the bugs you found, the decisions you'd make differently. Say plainly in the README that the project started from systemsengineering.info or aiengineering.info, and then show what's yours. A reviewer who finds out on their own that it's a tutorial project, when the README implied otherwise, will discount everything else.
```

## What makes a repository credible

A reviewer decides in a few minutes whether a repository is serious. Make these things obvious:

- **A README that explains and sells.** Its structure is below.
- **A one-command run.** `docker compose up` brings everything up with sample data. A second command runs the tests, and a third runs the benchmark or the failure tests.
- **An architecture diagram** and a **design document**: the RFC, with alternatives and trade-offs.
- **Tests that mean something.** Crash tests, invariant checks, attack suites, evals, not only unit tests.
- **Evidence.** Results with numbers, the commands that produce them, and honest limits.
- **A clean history.** Meaningful commit messages, no committed secrets, a license, a `.gitignore`.
- **A CI badge** showing that the tests pass.
- **One clear purpose.** One project per repository.

## The README

The README is the front page, and many reviewers never go past it. Use this order:

1. **Title and one-sentence pitch.** "A job scheduler that never loses or duplicates work, even when workers are killed."
2. **Why it exists.** The problem, in three sentences.
3. **Quick start.** Copy-paste commands and their expected output.
4. **Architecture.** A diagram and the two or three key decisions, with why.
5. **Guarantees and non-guarantees.** What it promises, and what it explicitly doesn't.
6. **Evidence.** A table of experiments, how to run each, and the results.
7. **Design notes.** Links to the RFC and decision records.
8. **Limitations and next steps.** Honest.
9. **Running the tests and benchmarks.**
10. **License and contact.**

Here's how a quick start should look. It's exact, and it shows what success looks like:

````markdown
## Quick start

Needs Docker and Java 25.

```bash
docker compose up -d --build        # PostgreSQL 18, the API, and two workers
./scripts/submit.sh 100             # submits 100 sample jobs
./scripts/status.sh
```

After about ten seconds, `status.sh` prints:

```
queued: 0  running: 0  succeeded: 100  dead: 0
```
````

## The evidence section

The evidence section is what separates your repository from the thousands of tutorial projects on GitHub. It's a table: experiment, how to run it, result, what it shows.

| Experiment | How to run | Result | What it shows |
|---|---|---|---|
| Worker crashes | `./chaos/kill-workers.sh 500` | [0] lost, [0] duplicated completions in [500] kills | Leases and fencing recover jobs from dead workers |
| Worker freezes | `./chaos/freeze-workers.sh 200` | [0] stale completions accepted | Fencing tokens reject a worker that woke up too late |
| Duplicate submissions | `./chaos/retry-storm.sh` | [10,000] requests, [1,000] jobs | Idempotency keys deduplicate client retries |
| Load | `./load/run.sh` | p99 submit < [X] ms up to [R] req/s; knee at [R'] | Capacity on one laptop (see `docs/performance.md`) |

The results are the numbers from *your* last run, with the date and machine in `docs/performance.md`.

Follow the table with a short paragraph headed "What I wouldn't trust yet". For the scheduler, that might be: tested only on one machine and one PostgreSQL primary; no test of a database failover; the load test generator ran on the same machine as the system. That paragraph signals maturity more than any number in the table.

## Security and privacy

```warn header="Never publish your employer's work"
If a project grew out of something at work, don't publish it, even in a sanitized form. Rebuild an equivalent from scratch with synthetic data. Your employer almost certainly owns what you wrote for them, and a reviewer who spots internal code in your portfolio will doubt your judgment.
```

Also:

- No secrets, tokens, internal hostnames, or customer data in any repository, screenshot, or recorded demo. A secret that was committed and then deleted is still in the history: scan the full history with a tool such as gitleaks, and if you find a real secret, rotate it.
- Check the licenses of your dependencies and of any code you copied.

## Make it run on someone else's machine

"Works on my machine" is the most common reason a portfolio project fails its first impression. Before you share a repository:

- **Test from a fresh clone in a clean environment**: a new directory at minimum, a fresh VM or a container with only Docker in it if you can.
- **Pin versions**: `postgres:18`, Java 25, exact dependency versions in the Maven `pom.xml`.
- **Put every dependency in Docker Compose**, so nothing needs installing except Docker and the JDK.
- **Say how long the first run takes** and roughly how much memory it needs.
- **Offer a local alternative** for anything that would need a cloud account. For the returns agent, that's the scripted model the project already includes, so a reviewer can run the evals without an API key.

Then ask a colleague to clone and run it without your help, and watch where they get stuck. Every place they hesitate is a fix to the README.

## Summary

- A portfolio of systems work is a repository a stranger can clone, run with one command, and verify.
- Show at most three projects: the scheduler as the flagship, a distributed-systems piece, and one matched to your target. Archive the rest.
- Credible repositories have a clear README, a one-command run, a design document, meaningful tests, evidence with numbers, a clean history, and CI.
- The evidence table and a "what I wouldn't trust yet" paragraph are what set your work apart.
- Never publish employer code or data; scan history for secrets.
- Test from a fresh clone, pin versions, and have someone else try it.
