A sample chain on "I checkpoint the agent's state in Postgres after each step":

1. *Why checkpoint?* So a crash resumes instead of repeating side effects.
2. *Why not just make every tool idempotent and rerun from the start?* I do make them idempotent; checkpointing also saves the model calls and time already spent.
3. *How much does a rerun cost?* About [N] tokens per task on average, from my traces.
4. *Why Postgres and not Redis?* The task state and the order data are already in Postgres, and I want the checkpoint and the business write in one transaction.
5. *Are they in one transaction?* For the label step, yes. For the refund, no: the payment call is external.
6. *So what happens if you crash after the payment call but before the checkpoint?* On resume the refund step runs again, with the same idempotency key, so the provider returns the original result.
7. *How do you know the provider honors that?* In my project it's a stub I wrote to honor it. With a real provider I'd check their documentation and test it in their sandbox.
8. *How long are keys kept?* **I don't know for real providers.** *(First stall.)*
9. *What if a resume happens after the key expired?* Then a duplicate is possible; I'd need my own record of completed refunds checked before calling.
10. *Would you add that?* Yes: a table of refunds per task, checked before the call, which also gives an audit trail.

**First stall:** step 8. The fix is to read how real payment providers document idempotency-key retention, and to add the local refund record from step 10 to the design, so the answer no longer depends on someone else's retention period.

Stalling is expected; that's how the drill finds gaps. What matters is that the answer at the stall was "I don't know", followed by reasoning, not a guess.
