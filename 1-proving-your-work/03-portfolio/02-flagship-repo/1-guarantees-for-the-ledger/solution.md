```markdown
## Guarantees

- Every transfer is double-entry: one debit and one credit of the same amount,
  written in one transaction. The sum of all entries is always zero.
  (`InvariantTest`, and the stress test checks it after every run.)
- No lost updates under concurrency: concurrent transfers touching the same
  accounts are serialized by row locks taken in account-ID order.
  (`ConcurrentTransferTest`, [10,000] transfers from [32] threads.)
- A transfer retried with the same idempotency key moves money once and
  returns the original result. (`IdempotencyTest`)
- An account can't go below zero unless it's configured to allow it.

## Non-guarantees

- No multi-currency: all amounts are in one currency, as integer minor units.
- One database: no replication, so durability is that of one PostgreSQL
  instance with its write-ahead log.
- Idempotency keys are kept for [24 hours]; a retry after that is a new transfer.
- No reversal API: correcting a mistake means a new, opposite transfer.
```

| Failure | What happens | Mechanism |
|---|---|---|
| Two transfers on the same account at once | One waits for the other | `SELECT ... FOR UPDATE`, ordered |
| Two transfers in opposite directions at once | No deadlock | Locks always taken in account-ID order |
| Client times out and retries | Original result returned | Unique idempotency key in the same transaction |
| Server crashes mid-transfer | Nothing applied, or everything | One transaction; PostgreSQL's WAL |
| Insufficient funds | `409` with a reason; nothing written | Balance check inside the locked transaction |

Note what's *not* claimed: "exactly-once transfers" without qualification, or "highly available". Each line is backed by a named test, so a reviewer can go from the README straight to the proof.
