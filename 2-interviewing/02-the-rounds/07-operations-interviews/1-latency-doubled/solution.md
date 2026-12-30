> "First, is it hurting users badly enough to mitigate now? If there was a deploy around 14:00 and the rollback is safe, I'd roll back first and investigate after. Assuming we can investigate for a few minutes:
>
> p50 is unchanged and only the tail moved, which suggests something affecting a subset of requests: a particular endpoint, tenant or query, or requests that wait on a contended resource, rather than everything getting slower."

Then, in order:

1. **What changed at 14:00?** Deploys, config, flags, scheduled jobs (a nightly report starting at 14:00 in another timezone?), traffic. *A match narrows the search immediately.*
2. **Break p99 down by endpoint and by tenant.** *If one endpoint or one customer accounts for it, investigate that path; if it's spread evenly, look at shared resources.*
3. **Traces of slow requests:** which span grew? *Database, a downstream call, or time waiting before the handler even starts (a queue or a pool).*
4. **Connection pool and thread metrics:** pool wait time, active connections, thread counts. *Rising wait time on acquiring a connection means requests are queuing for the pool: the tail grows while the median stays the same.*
5. **Database:** slow query log, lock waits, and plans of the hot queries. *A lock held by the 14:00 batch job, or a plan change after a table grew, fits "tail only, no errors".*

> "Once I have a hypothesis, I'd confirm it: for example, if the batch job holds locks, pausing it should bring p99 back. Then I'd fix it properly (move the job, batch it in smaller transactions), and add an alert on pool wait time so we'd catch it earlier."

What's being scored: mitigation first, reading the p50/p99 shape, asking what changed, going from metrics to traces to the specific resource, and confirming before fixing.
