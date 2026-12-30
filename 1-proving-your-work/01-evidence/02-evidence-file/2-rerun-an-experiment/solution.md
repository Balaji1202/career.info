An example for the scheduler's load test:

```text
2026-12-02  Durable task scheduler, load test rerun
  Command:    ./load/run.sh --rate 400 --duration 120s
  Conditions: 2023 laptop, 8 cores, 16 GB; Java 25; PostgreSQL 18 in Docker
              with default settings; [200,000] finished jobs in the table.
  Before fix: p99 submit [X] ms at 400 req/s; claim query [Y] ms (EXPLAIN ANALYZE)
  After fix:  p99 submit [X'] ms; claim query [Y'] ms
  Differs:    My "before" p99 was worse than the tutorial's. My table had more
              finished jobs, so the sequential scan was longer. The partial index
              made the claim query independent of finished jobs, so "after" is close.
```

The difference is a gift. "My numbers were worse than the reference before the fix, because my table had more finished jobs, which is exactly the case the partial index is for" is a better interview answer than any single number. It shows you understand what the fix depends on.

If your rerun can't reproduce an improvement at all, that's important too: remove the claim, or narrow it until it's true.
