**A: payments platform**

1. **Durable task scheduler.** "A job scheduler that never loses or duplicates work, even when workers are killed or frozen."
2. **Ledger.** "A double-entry ledger whose totals stay exact under thousands of concurrent transfers and client retries."
3. **Outbox pipeline.** "Order events published through a transactional outbox: hundreds of injected relay crashes, no lost events."

**B: AI assistant that takes actions**

1. **Returns agent.** "An LLM agent that issues refunds safely: checkpointed, idempotent, approval-gated, and evaluated in CI."
2. **Durable task scheduler.** (Same pitch.)
3. **Sandbox runner.** "Running untrusted code safely: namespaces, cgroups, and no network, checked by an attack suite of ten hostile programs."

Why they differ:

- The **ledger** and **outbox** speak directly to a payments team: money must be exact and events must not be lost. For the AI team they're good but less relevant.
- The **returns agent** is the most relevant project for B and less so for A. Notice, though, that its safety comes from payments-style engineering: idempotency keys, checkpoints, and limits in code. Mention that in an A interview if it comes up.
- The **sandbox** shows the B team you take "an AI that takes actions" seriously as a security problem.
- The **scheduler** is in both. It's the broadest evidence you have, which is why it's the flagship.

The Raft store is missing from both lists. It's impressive, but neither role is about consensus. It stays public, just not pinned, and it's a strong story for a deep dive if a team cares.
