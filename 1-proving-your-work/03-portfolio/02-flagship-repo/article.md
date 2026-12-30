# The flagship repository

When a design system ships, it doesn't ship as a folder of components. It comes with a documentation site, a changelog, example apps, and a clear statement of what's supported. That's what makes teams trust it enough to adopt it.

Your flagship repository deserves the same treatment. For most readers of this guide it's the [durable task scheduler](https://balaji1202.github.io/systemsengineering.info/capstone-rfc.html): it's the project that touches the most of what you've learned, and the one interviewers are most likely to open. This article polishes it.

## What reviewers actually do

Before deciding what to polish, look at what a reviewer does with a repository, in roughly this order:

1. Scan the README.
2. Open the tests directory.
3. Glance at the commit history.
4. Run one command, if it looks easy.
5. Read one design document, if something caught their interest.

Each of those five moments should be satisfying. The common reasons a reviewer gives up are the mirror image: it doesn't run, there are no meaningful tests, no decision is explained, it looks copied from a tutorial, or there are secrets in the history.

## The first screen

Everything a reviewer needs to decide whether to keep reading should fit in the first screen of the README:

- The one-sentence pitch and the problem.
- An architecture diagram.
- A short demo: a GIF or a 60 to 90 second video that shows jobs being submitted, a worker being killed, the jobs recovering with nothing lost, and the dashboard.

The demo does in a minute what paragraphs can't: it shows the system surviving the failure it was designed for.

## Guarantees and non-guarantees

The most important section after the quick start says precisely what the system promises and what it doesn't. For the scheduler:

```markdown
## Guarantees

- A job accepted with `201 Created` is never lost, even if every worker crashes.
- A job's completion is recorded exactly once: a worker whose lease expired
  can't overwrite the result of the worker that took over.
- Retrying a submission with the same `Idempotency-Key` never creates a
  second job.

## Non-guarantees

- Execution is at-least-once. A handler can run more than once (a worker can
  crash after doing the work and before recording it), so handlers must be
  idempotent.
- No ordering between jobs beyond "earliest run_at first, roughly".
- One PostgreSQL primary: if it's down, submissions fail and workers wait.
```

Then a failure table: for each thing that can go wrong, the mechanism that handles it.

| Failure | What happens | Mechanism |
|---|---|---|
| Worker crashes mid-job | Another worker picks the job up after the lease expires | Leases with expiry |
| Worker freezes, then wakes up | Its completion is rejected | Fencing token checked in the completion query |
| Client retries a submission | The existing job ID is returned | Unique idempotency key |
| A job fails every time | Moved to `dead` after `max_attempts` | Attempt counter, dead state |
| Database is down | `/readyz` fails, load balancer stops sending traffic, workers back off | Readiness check, retries with jitter |

```warn header="Precision is credibility"
"Exactly-once processing" is not true of this system, and an experienced reviewer knows it can't be. "At-least-once execution with exactly-once completion" is true. Writing the precise version shows you understand the difference; writing the loose one makes a reviewer doubt every other claim in the README.
```

## The docs folder

Behind the README, a `docs/` folder holds the substance. A reviewer will open one or two of these, so each must stand on its own:

- `docs/design.md`: the RFC, updated to match what you built, with requirements, estimates, alternatives, failure modes, and trade-offs. See [design documents](https://balaji1202.github.io/systemsengineering.info/design-docs.html).
- `docs/adr/`: a handful of [architecture decision records](https://balaji1202.github.io/systemsengineering.info/maintainability-adr.html), one per real decision: why PostgreSQL rather than Redis for the queue, why leases rather than advisory locks, why fencing tokens.
- `docs/performance.md`: the [load test](https://balaji1202.github.io/systemsengineering.info/load-test.html), the knee of the curve, p99 at each load, and the conditions.
- `docs/threat-model.md`: who can submit jobs, what a malicious payload could do, and what you did about it.
- `docs/runbooks/`: one [runbook](https://balaji1202.github.io/systemsengineering.info/runbooks-on-call.html) per alert: what it means, how to check, and what to do.

```smart header="Update the RFC"
Your RFC was written before the code. Some decisions changed while you built it. Don't hide that: add a short "What changed and why" section at the end. Two decisions you reversed, with the evidence that made you reverse them, are more convincing than a design that was magically right the first time.
```

## Quality

Go through this list and tick each item, or write down why not:

- **Tests**: unit, integration, crash and freeze, and the load test. CI runs everything except the long load test on every push.
- **Static checks**: formatting, a linter, a dependency vulnerability scan, and a secret scan of the full history.
- **A reproducible build**: a multi-stage Dockerfile with a pinned base image and a non-root user.
- **Observability**: metrics, traces, and the Grafana dashboard JSON committed, with the alert rules.
- **Deployment**: manifests for a local Kubernetes cluster, validated in CI, if you built that part.

## Honesty

Add a table that says what you verified and how, and what you didn't:

| Claim | Verified how | Not verified |
|---|---|---|
| No lost jobs on worker crash | [500] `kill -9` runs, `chaos/kill-workers.sh` | Crashes of the database itself |
| p99 under [X] ms at [R] req/s | `load/run.sh` on one laptop | Production-like hardware, separate load generator |
| Runs on Kubernetes | `kind` cluster on my machine | Any cloud provider |

This table does more for your credibility than any polish. It tells a reviewer that every other claim in the repository has been checked, because you've said which ones haven't.

## The demo, live

In interviews you'll be asked to walk through your project, sometimes with screen sharing. Prepare two versions.

**Five minutes:**

1. **The problem.** Run a naive worker pool, kill a worker, show a job lost.
2. **Your system.** Run the same test: nothing lost. Show the lease and fencing token on the job row in the database.
3. **The evidence.** The chaos run output and the load-test chart.
4. **A failure you caused and fixed.** The bug your tests found, and the fix.
5. **Operations.** The dashboard, and an alert firing during the test.

**Fifteen minutes:** the same, plus one deep dive the interviewer chooses: the claim query and its index, the fencing check, or the load test's knee.

Rehearse both with a timer. Keep a recording of a good run as a fallback: live demos fail, and a calm "let me show you the recording instead" is fine.

## Release hygiene

Tag a version (`v1.0.0`), write short release notes, and keep a `CHANGELOG.md`. Disable the features of the hosting platform you won't maintain, such as issues or discussions, or check them regularly. A finished project with no open issues looks better than one with a dozen unanswered ones.

## Summary

- Reviewers scan the README, open the tests, glance at history, maybe run it, and read one document. Make each step satisfying.
- The first screen has the pitch, the problem, a diagram, and a short demo.
- State guarantees and non-guarantees precisely, with a failure table.
- A `docs/` folder holds the updated RFC, decision records, performance, threat model, and runbooks.
- A "verified and not verified" table makes the rest believable.
- Prepare a five-minute and a fifteen-minute demo, with a recording as a fallback.
