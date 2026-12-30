Example bullets (numbers are placeholders):

1. **Concurrency:** "Implemented a double-entry ledger in Java and PostgreSQL with row locks taken in account-ID order; a stress test of [10,000] concurrent transfers kept the total balance exact, where a naive read-then-write version lost [N] updates."
2. **Idempotency:** "Made the transfer API idempotent with client-supplied keys stored in the same transaction as the transfer; a retry storm of [N] duplicate requests moved money exactly once."
3. **Crash recovery:** "Verified the ledger's crash safety by killing PostgreSQL mid-transfer [N] times; every restart recovered to a balanced state, with no half-applied transfers."

Checking them:

| Bullet | Interesting "how?" | Number | Yours |
|---|---|---|---|
| 1 | Why the lock order? Why not SERIALIZABLE? | Yes, with a baseline | Yes |
| 2 | Why the same transaction? What if the first attempt is still running? | Yes | Yes |
| 3 | What did you expect to break? What does "balanced" mean exactly? | Yes | Yes, but it mostly shows that PostgreSQL's transactions work |

For one page, pick **bullet 1**. It has a baseline (the naive version), which makes the number meaningful, and the "how?" leads straight into isolation levels and locking, which is deep, well-trodden interview ground where you have real experience. Bullet 3 is the weakest: the database's write-ahead log does most of the work, so the bullet claims less than it seems to. Keep it in the master resume and use it in a deep dive, where you can say exactly that.
