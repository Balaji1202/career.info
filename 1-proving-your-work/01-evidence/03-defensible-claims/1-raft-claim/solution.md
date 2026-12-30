| Field | Example |
|---|---|
| Project | Raft key-value store in Java |
| Problem | Keep a replicated key-value store consistent while nodes crash, restart, and get partitioned |
| What I did | Leader election, log replication, and the commit rules from the Raft paper; persistence of term, vote, and log; a linearizability-style checker for client histories |
| How I verified | Randomized fault injection: crashes, restarts, and partitions during concurrent writes. Seeded two known bugs to check the tests catch them |
| Result | No lost acknowledged write and no checker violation in [N] runs of [D] seconds; both seeded bugs found, in [k] and [m] runs |
| Evidence link | `chaos/run.sh`, `docs/fault-injection.md`, `docs/seeded-bugs.md` |
| Limits | In-process simulated network, not real machines; no snapshots or membership changes; the checker covers single-key operations only |

Two things make this row strong:

- **The seeded bugs.** "My tests pass" says little on its own: maybe the tests are weak. "My tests found two bugs I planted on purpose" says the tests have teeth.
- **The limits are specific.** An interviewer who knows Raft will ask about membership changes and snapshots within minutes. Listing them first shows you know where your implementation stops, and lets you steer the conversation to what you did build.
