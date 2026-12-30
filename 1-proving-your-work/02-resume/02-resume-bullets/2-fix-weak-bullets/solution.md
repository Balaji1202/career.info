1. **Fails:** "how?" (it's a technology list) and number.
   **Rewrite:** "Replaced a dual write between the orders database and Kafka with a transactional outbox; [N] injected relay crashes lost no events, and idempotent consumers applied each event once."

2. **Fails:** "yours" (what was your part?) and number.
   **Rewrite:** "Extracted the notifications service from the monolith: defined its API contract, ran old and new paths in parallel for [two] weeks comparing outputs, and cut over with no lost notifications."

   If your part really was smaller, say so: "Contributed the contract tests that gated the notifications extraction" is honest and still specific.

3. **Fails:** "how?" and number. Calling an API is not the interesting part.
   **Rewrite:** "Built a returns agent that issues refunds through idempotent, checkpointed tool calls with manager approval above a threshold; an eval suite of [N] cases runs in CI and caught a prompt regression before merge."

4. **Fails:** all three. It's a duty.
   **Rewrite:** "Led the response to a checkout outage caused by connection-pool exhaustion: restored service in [25] minutes, wrote the postmortem, and added a pool-saturation alert that fired [8] minutes earlier in the next drill."

The pattern is the same each time: replace the noun ("architecture", "migration", "agent", "on-call") with one specific thing you did, how you checked it, and what happened.
