An example, for Asha's request to work on the orders service.

**Request:** "For the next two sprints, I'd like to spend about a day a week on the orders service, starting with the account-page latency fix, with Sam reviewing my work."

**One page:**

> **What I've built and measured**
> - A job scheduler in Java and PostgreSQL that loses no jobs when workers are killed or frozen ([500] injected failures); load-tested with a before and after.
> - A ledger that keeps balances exact under [10,000] concurrent transfers.
> - At work: measured the account page's API calls; `GET /api/orders` has a p95 of 1.4 s, and a trace shows an N+1 pattern.
>
> **What I can do now**
> - Read query plans and fix slow queries; design retries and idempotency; build, containerize, and monitor a small service.
>
> **The problem here**
> - The account page waits 1.4 s (p95) for `GET /api/orders`, about 60,000 views a week. Proposal: an index and a join, behind a flag, target p95 under 300 ms. Sam has seen the analysis.
>
> **What I'm asking for**
> - A day a week for two sprints, with Sam reviewing. The checkout redesign stays on schedule: I'll take the orders work on Thursdays, and flag early if anything slips.

**Answers to the reactions, in brief:**

- *"We need you on your current work":* "Understood. Can we try one day a week for two sprints? If the checkout redesign slips, I'll stop and tell you."
- *"Are you sure?":* "I'm not leaving the frontend; I want to own both ends. Half our slow screens are slow because of the API."
- *"Not your role":* "What would the path look like here? What would you need to see?"
- *"After the release":* "Sure. Can we put [date] in the calendar now?"
- *"Which team?":* "The orders service first, because I've already measured the problem, and possibly the platform team's job queue later."

Check: is the request something your manager could say yes or no to? It names a time share, a duration, a service, a first task, and a reviewer, so yes.
