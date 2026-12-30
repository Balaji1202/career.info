1. "Replaced a dual write with a transactional outbox; [N] injected relay crashes lost no events, and consumers deduplicate by event ID so each event takes effect once."

   Delivery is still at-least-once. What's exactly-once is the *effect*, and only because the consumers are idempotent. Saying it precisely is what a reviewer who knows Kafka listens for.

2. "Built a returns agent with checkpoints, idempotent refunds, a manager-approval step over a threshold, and an eval suite that runs in CI and caught a regression."

   "Production-grade" is a judgment the reader makes. Listing the production properties lets them make it. And it never ran in production: don't imply it did.

3. "Load-tested the scheduler to find its knee: p99 submit latency stayed under [X] ms up to [R] req/s on one laptop, then rose sharply."

   Throughput at a p99 of 2 seconds isn't a useful capacity number. The interesting result is the knee, the load where latency starts climbing, with the conditions stated.

4. "Diagnosed and fixed slow PostgreSQL queries with `EXPLAIN (ANALYZE)`: a stale-statistics misestimate and a missing partial index; one fix shipped at work, cutting p95 from [X] to [Y] ms."

   "Expert" invites the hardest questions in the loop. Describe what you did; let the specifics show the depth.
