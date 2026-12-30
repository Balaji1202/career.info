**"Why did the naive version drift, exactly?"**

> Two transfers read the same account balance, each computed a new balance, and the second write overwrote the first: a lost update. Under READ COMMITTED, PostgreSQL doesn't stop that for a read-then-write in application code. My version locks both account rows with `SELECT ... FOR UPDATE` in a fixed order, by account ID, so two transfers between the same accounts can't deadlock. I also considered a conditional update (`UPDATE ... SET balance = balance - $1 WHERE id = $2 AND balance >= $1`) and SERIALIZABLE with retries; I chose row locks because [your reason].

**"What happens if the client times out and retries a transfer?"**

> The client sends an idempotency key. The key has a unique constraint, and the transfer and the key are written in the same transaction, so a retry finds the existing transfer and returns its result instead of moving money again. If the first attempt is still in flight, the second insert waits on the unique index until the first commits, then hits the conflict, and the server returns the stored result.

Why these two: the first tests whether you understand the bug, not just the fix. The second tests whether you thought about the network, not just the database. Both are questions an interviewer who has built payment systems asks in the first two minutes.

Your answers should match your code. If your version used SERIALIZABLE, say so, and be ready for "how did you handle serialization failures?"
