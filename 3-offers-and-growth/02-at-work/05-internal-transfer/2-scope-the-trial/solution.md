> **Trial: load testing for the job queue**
>
> **Problem.** The job queue has no load test. Twice this year, a change slowed job claiming under peak load, and it was found in production.
>
> **Deliver.**
> 1. An open-loop load test for the queue's submit and claim paths, runnable locally and in CI.
> 2. A baseline: throughput and p99 claim latency at today's peak load and at twice that, on the CI runner.
> 3. A CI job that runs a short version on every merge to main and fails if p99 claim latency regresses by more than [20] percent against the baseline.
> 4. A one-page write-up of where the queue's knee is, and what limits it.
>
> **Success measures.** The CI check runs on every merge for the last 30 days of the trial, with fewer than [one] false alarm a week. The write-up is reviewed by the team's tech lead.
>
> **Not in scope.** Fixing any performance problem the load test finds (I'll report it and propose a fix); load testing other services.
>
> **Checkpoints.**
> - Day 30: load test running locally; baseline numbers shared with the team.
> - Day 60: CI job running, in warning mode only.
> - Day 90: CI job failing builds on regressions; write-up reviewed; trial review with both managers.

Why this scope works: it uses what you learned building and [load-testing the scheduler](https://balaji1202.github.io/systemsengineering.info/load-test.html), it fixes a problem the team has felt twice, it has a measurable end state, and the "not in scope" line stops it growing into an open-ended performance project.
