# Proposals and reviews

You've measured a slow endpoint and talked to its owner. Now you want to change a system someone else owns, and they have no reason yet to trust your analysis of it. A pull request description explains one change; a proposal has to earn that trust before any code is written.

Done well, this builds your reputation fast. Done badly, with a long, vague, defensive document, it ends the conversation. This article covers writing a short, evidence-first proposal for [the problem you found](info:find-a-problem), getting it reviewed, and, once the change has shipped, turning it into lasting evidence with a retrospective.

## The one-page proposal

Keep it to one or two pages. Busy people read short documents. Use these sections:

1. **Summary.** Two sentences: the problem and the proposed change.
2. **Problem and evidence.** Numbers, a screenshot, a trace. Who's affected.
3. **Proposed change.** Concrete: the endpoint, the query, the index, the cache key, the contract. A reviewer should be able to picture the diff.
4. **Expected effect.** A target number, and how you arrived at it.
5. **Risks and how you'll limit them.** What could break, how you'll roll it out, and how you'll roll it back.
6. **How we'll measure success.** The same metric as the baseline, and when you'll report.
7. **Alternatives considered.** At least one, including "do nothing", and why not.
8. **Questions for reviewers.** What you're unsure about.

The last section matters more than it looks. Asking shows you know the limits of what you can see from outside, and it turns the review from a verdict on you into a collaboration.

## A worked example

> **Summary.** `GET /api/orders` has a p95 of 1.4 s and drives the slowest screen in the app. I propose adding a composite index and replacing a per-order lookup with a join, aiming for a p95 under 300 ms.
>
> **Problem and evidence.** Over the last 14 days (APM): p50 220 ms, p95 1.4 s, p99 3.8 s; 22 percent of requests take over 1 s. The account page shows a spinner for that long, on about 60,000 views a week. In a typical slow trace, 1.1 s goes to 38 sequential queries on `order_items`: an N+1 pattern. `EXPLAIN ANALYZE` of the main query shows a sequential scan of `orders` filtered by `user_id` (plan attached).
>
> **Proposed change.** (1) `CREATE INDEX CONCURRENTLY ON orders (user_id, created_at DESC)`. (2) Replace the per-order item lookup with one query: `WHERE order_id = ANY($1)`. No change to the API contract.
>
> **Expected effect.** The main query should become an index scan; the 38 item queries become one, which removes about 1 s from the slow cases. Target: p95 under 300 ms.
>
> **Risks.** Building an index on a large table: `CONCURRENTLY` avoids blocking writes; run it off-peak. The index adds a little write cost on `orders`. The query change is covered by existing tests, plus a new test comparing old and new results for 1,000 sampled users. Roll out behind a flag at 1, 10, 50, then 100 percent; roll back by turning the flag off. The index can be dropped safely.
>
> **Measurement.** p50, p95, p99, and error rate on the same dashboard, for the week before and the week after. I'll post the results in the team channel.
>
> **Alternatives.** *Cache the response:* helps repeat views, not the first one, and adds invalidation risk. *Paginate the page:* a product change, larger scope. *Do nothing:* the spinner and the support tickets continue.
>
> **Questions.** Is `orders` partitioned in production? Do any reporting jobs scan it in a way a new index would affect?

(The numbers are illustrative.) Notice what it does: every claim has a number, the change is small and reversible, and the questions show humility. That's what gets approved.

If [query plans](https://balaji1202.github.io/systemsengineering.info/query-plans.html) or [indexes](https://balaji1202.github.io/java.info/indexes.html) are still shaky for you, read those first. The reviewer will ask about them.

## Ask for the review well

1. **Choose the reviewer.** The engineer who knows that area best, ideally the owner you already [talked to](info:find-a-problem#talk-to-the-owner-first). Ask your lead if you're not sure who.
2. **Ask for a small favor.** "Could you give me 30 minutes to review a one-page proposal for the orders endpoint? I'd like your feedback before I write any code."
3. **Send the document a day ahead.** People give better feedback with time to think, and the meeting becomes a discussion instead of a reading.
4. **In the meeting, listen more than you defend.** Take notes. When someone objects, ask what risk or constraint is behind it. A good objection is a bug found for free.
5. **End with a decision.** Ask: "What would you need to see to be comfortable approving this?" Write down the answer.
6. **Follow up the same day** with a short summary of what was agreed, and update the document.

## Handling objections

- **"We can't add an index to that table."** Ask why. Perhaps it's very write-heavy, or migrations on it have caused trouble before. Offer a safer path: build it concurrently off-peak, or test it on a replica first.
- **"That's not your area."** Agree, and say you'd like an engineer from the owning team to own the review and the merge; you'll do the work and learn from it.
- **"We're planning to rewrite that service."** Ask when. If it's months away, a small fix may still be worth it; if it's soon, offer your evidence to the rewrite instead.
- **"Why do you think it'll work?"** Show the plan and the numbers, and offer a cheap experiment: a test on staging, or the flag at 1 percent.

You're not trying to win an argument. You're trying to ship a measured improvement and build trust while doing it.

```warn header="Don't ambush"
Sending a pull request to another team's service without talking to them first feels like an ambush, however good the change is. The proposal and the review are how you earn the right to send the pull request.
```

## Ship it and report

Once it's approved, do what you said: the change, the tests, the staged rollout, the measurement. Then report the result in the place you promised, with the same metric as the baseline:

> The orders change is at 100 percent. p95 on `GET /api/orders` went from 1.4 s to [260] ms over the week, p99 from 3.8 s to [540] ms, with no change in error rate. Thanks to Sam for the review and the tip about the reporting job.

Report honestly if you missed the target. "We reached 450 ms, not 300; the remaining time is in the pricing service call, which I'd like to look at next" is still a success, and it's more believable than a perfect result.

## The retrospective

Shipping a fix at work is the strongest evidence you can have: level 5 on the [proof ladder](info:defensible-claims#the-proof-ladder). Don't let it fade. Within a few days, write a short retrospective, five questions answered in a few lines each:

- **What did I learn?** Three things you could now explain to a colleague.
- **What surprised me?** Where was your intuition wrong?
- **What was harder than expected, and why?**
- **What will I repeat?** Habits that worked.
- **What will I change?** Habits that didn't.

Then turn it into evidence: an entry in your [evidence file](info:evidence-file), a claim, and a story you can tell in an interview. Note who reviewed it; their name is the strongest part of "seen by".

## What goes wrong

- **Long, vague proposals** that nobody finishes.
- **No numbers**, so there's nothing to agree on.
- **Defensiveness.** Argue with every comment and people stop making them.
- **No rollout or rollback plan**, which makes reviewers nervous.
- **Overpromising.** "This will make everything ten times faster." Promise a target you can justify.
- **Shipping and moving on** without reporting the result or writing it down.

## Summary

- A proposal is one or two pages: summary, evidence, concrete change, expected effect, risks, measurement, alternatives, and questions.
- Every claim has a number; the change is small and reversible; the questions show humility.
- Pick the reviewer carefully, send the document a day ahead, listen, and end with "what would you need to see?"
- Treat objections as information about the system, and offer a cheaper experiment.
- Ship as planned, and report the result against the baseline, honestly.
- Write a five-question retrospective, and add the result to your evidence file.
