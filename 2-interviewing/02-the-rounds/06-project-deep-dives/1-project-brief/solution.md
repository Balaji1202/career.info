A sample for the returns agent. The numbers are placeholders: use only numbers you measured yourself.

**Problem and constraints.** An online store's support team handles return requests by hand. The agent reads the email, checks the order and policy, creates a label, and issues the refund, with a manager approving refunds over $100. It must never refund twice, never refund more than the order total, and survive crashes mid-task.

**Architecture** (60 seconds). Email arrives → task created in Postgres → agent loop with four tools (get order, check policy, create label, issue refund) → checkpoint after each step → approval step pauses the task for amounts over $100 → reply drafted and sent. Every model and tool call is traced.

**Three decisions.**

1. *Refund tool takes an order ID, not an amount.* Alternative: let the model pass the amount. Rejected because a prompt-injected email could set it.
2. *Checkpoint after each step in Postgres.* Alternative: rerun from scratch on failure. Rejected because creating a label twice costs money and confuses customers.
3. *A rubric grader for replies, plus exact checks for decisions.* Alternative: exact-match on reply text. Rejected because correct replies vary in wording.

**The bug that taught me most.** A resumed task after a crash issued the refund call again; the payment stub accepted it because my idempotency key included a timestamp. Found by the crash-injection test. Fixed by deriving the key from task ID and step only.

**Evidence.** Eval set of [N] cases (from [source], including [K] adversarial emails); decisions correct in [X] of [N]; replies passing the rubric [Y] of [N]; grader agreed with my own labels on [M] of [P] sampled cases. Cost per task [$] and p95 duration [s], measured over [N] eval runs with [model]. Crash test: killed the process at each step [R] times; zero duplicate refunds.

**Limits.** English only. One item per return. No real payment provider (a stub with idempotency semantics). The eval set is small, so differences under a few points between prompts aren't meaningful.

**What I'd change.** Sample real conversations into the eval set weekly; add a second model as a fallback; move approvals to a proper queue with reminders.

The test: could a skeptical interviewer check every number from your repository? If not, add the method or remove the number. See [the returns agent plan](https://balaji1202.github.io/aiengineering.info/agent-plan.html) for the full design.
