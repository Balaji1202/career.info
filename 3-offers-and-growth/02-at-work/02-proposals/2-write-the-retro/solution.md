**Retro: orders endpoint fix**

- **Learned:** how to read an `EXPLAIN ANALYZE` plan on real production data; why `CREATE INDEX CONCURRENTLY` can't run inside a transaction (our migration tool wraps every migration in one, so it needed a special flag); and how to roll out a backend change behind a flag.
- **Surprised:** I expected the index to be most of the win. It was the N+1: the 38 item queries were [70] percent of the slow cases' time.
- **Harder than expected:** getting the comparison test to cover edge cases. Production data had orders with no items and items with deleted products, which my first version didn't handle.
- **Repeat:** talking to the owner before writing anything; sending the document a day early.
- **Change:** I underestimated the migration work by two days. Next time, ask "how do migrations work here?" before estimating.

**Evidence-file entry:**

```text
2026-04-22  Work: orders endpoint on the account page
  Did:      Proposed and shipped an index and an N+1 fix to GET /api/orders,
            behind a flag, staged 1/10/50/100 percent.
  Checked:  Comparison test of old vs new results (sampled + edge cases);
            APM, week before vs week after.
  Numbers:  p95 1.4 s -> [260] ms, p99 3.8 s -> [540] ms; errors unchanged.
            (Internal: use relative numbers publicly.)
  Links:    proposal doc (internal), PR #[N], dashboard screenshot
  Seen by:  Sam (owner, reviewer), Priya (staff engineer), team channel
```

**Claim:** "Traced the account page's slowest API to an N+1 pattern and shipped an index and query fix behind a flag, cutting p95 by [80] percent with no change in error rate."

The relative number keeps it safe to put on a public resume, and "shipped behind a flag" puts it at level 5 of the proof ladder.
