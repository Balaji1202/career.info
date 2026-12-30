Two example entries that are often missed, because they don't feel like "evidence" at first. The first is from Asha, a frontend engineer moving to backend, whose orders-endpoint problem returns in [Find a problem](info:find-a-problem):

```text
2026-03-08  Work: orders endpoint on the account page
  Did:      Measured the endpoint from the browser and from our APM, found an
            N+1 pattern in the trace, and wrote it up for the backend team.
  Checked:  APM numbers over 14 days; HAR file from three page loads.
  Numbers:  p95 [1.4] s, p99 [3.8] s; [38] sequential queries in a slow trace.
  Links:    docs/orders-latency.md (internal), ticket ORD-[N]
  Seen by:  [backend owner] in a 20-minute walkthrough

2026-09-30  Raft key-value store, fault injection
  Did:      Seeded two known bugs (no term check on AppendEntries replies,
            commit of an entry from an earlier term) to check that my fault
            injection could find them.
  Checked:  [N] randomized runs with crashes and partitions per seeded bug.
  Numbers:  Bug 1 found in [k] runs; bug 2 found in [m] of [N] runs. TO RERUN
            with the final version and a longer run.
  Links:    repo/raft-kv, chaos/run.sh, docs/seeded-bugs.md
  Seen by:  nobody yet
```

The first is evidence even though you haven't fixed anything yet: you found and measured a real problem, and someone who owns the system looked at it. It's the start of [finding a problem](info:find-a-problem) at work.

The second records a test of your *tests*. Showing that your fault injection catches bugs you planted is a stronger claim than "my tests pass", and it's exactly what a skeptical interviewer asks about.

Check your five entries:

- Does each have a number with conditions, or an honest "to rerun"?
- Could someone else open each link and see the thing?
- Does at least one say who else saw it?
