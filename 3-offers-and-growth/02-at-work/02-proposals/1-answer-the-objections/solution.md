1. **Ask first:** "Do you know which index it was, and how big the slowdown was?" Then: "Could we measure the write cost on a replica or staging under the sale's write rate before deciding? If it's significant, the join change alone removes most of the time (the 38 queries), and we could ship that first and decide about the index separately."

   *Change:* split the proposal into two steps, the query change first (no schema risk), the index second, gated on a measured write-cost test. The objection taught you about the system's history; the plan gets safer.

2. "Good point. The sample was random, so it's mostly small accounts. I'll add the [50] users with the most orders, plus users with zero orders and orders with no items, as explicit cases."

   *Change:* add those edge cases to the comparison test. Priya found a real gap.

3. "Caching would help repeat views. My worry is the first view, which is most of the account page's traffic [check this], and invalidating it when an order changes. Could we fix the query first, measure, and add caching only if we're still above target?"

   *Change:* none to the plan, but add caching to "Alternatives" with this reasoning and the data that would change your mind. If the data shows most views are repeats, Sam's right, and you should say so.

4. "The change is behind a flag, so the runbook step is to turn the flag off, which anyone on call can do. I'll add that to the orders service runbook and tell the on-call engineer the day of each rollout step. I'll also watch the dashboards during each step."

   *Change:* add a rollback runbook entry and a line on who's watching each step.

Notice the pattern: each answer starts by taking the concern seriously, often with a question, and most of them make the proposal better. That's what reviewers remember: not whether you were right, but whether you were easy to improve.
