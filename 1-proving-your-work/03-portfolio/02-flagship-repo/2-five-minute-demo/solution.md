A script for the scheduler:

| Time | Show | Say | Run |
|---|---|---|---|
| 0:00 | README first screen | "Background jobs that must never be lost or done twice. Here's why that's hard." | none |
| 0:30 | Terminal, naive pool | "A naive worker pool. I'll submit 100 jobs and kill a worker mid-run." | `./demo/naive.sh` |
| 1:15 | Output: 99 succeeded | "One job is gone: the worker took it and died." | none |
| 1:30 | Same test, my system | "Same test with leases and fencing." | `./demo/scheduler.sh` |
| 2:15 | Output: 100 succeeded; `psql` showing a job row | "The job whose worker died was re-leased after [10] seconds. Here's its lease owner and fencing token." | `./demo/show-job.sh 42` |
| 3:00 | `docs/performance.md` chart | "Load test: p99 stays under [X] ms up to [R] req/s on my laptop, then climbs." | none |
| 3:45 | The fencing bug commit | "My freeze test found a bug: a worker that woke up late could still write its result. The fix is one condition in the completion query." | none |
| 4:30 | Grafana | "Here's the dashboard during the kill test: the dip and the recovery." | none |
| 5:00 | Stop | "Where would you like to dig in?" | none |

Things a rehearsal usually reveals:

- Containers take longer to start than you remember. Start everything *before* the call.
- Font size: make the terminal readable on a shared screen.
- The step you're proudest of runs long. Cut words there first.
- End with a question, not a summary. The interviewer choosing where to dig is the whole point of a demo.
