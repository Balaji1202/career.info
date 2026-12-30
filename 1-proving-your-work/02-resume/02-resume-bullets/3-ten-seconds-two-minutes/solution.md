Bullet: "Built a Raft-based replicated key-value store in Java with a history checker; randomized crash and partition testing over [N] runs found both bugs I had seeded and none in the final version."

**Ten seconds:**

> I built Raft to really understand consensus, and the hard part was proving it was correct. So I wrote randomized fault injection plus a checker for client histories, and checked the tests by planting bugs they had to find.

**Two minutes, outline:**

- **Alternatives:** testing only hand-written scenarios (rejected: the dangerous interleavings are the ones you don't think of); a real multi-machine cluster (rejected for a first version: slow and nondeterministic, so failures can't be replayed). I used an in-process network with a seeded random scheduler, so every failing run can be replayed from its seed.
- **A failure I hit:** [for example, a leader committed an entry from an earlier term by counting replicas, which the Raft paper's figure 8 warns about. The checker caught a lost acknowledged write after [k] runs; the fix was to only count replicas for entries from the current term.]
- **Verification:** [N] runs of [D] seconds each with crashes, restarts, and partitions; the two seeded bugs were found in [k] and [m] runs.
- **What I'd do differently:** write the history checker first, before the implementation, and add snapshots, which I left out.

Timing matters. Most people's first two-minute answer takes four. Cut until it fits, then stop and let the interviewer choose where to dig.
