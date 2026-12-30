# Shifting your work

One ticket in a new area is a start. A career change is when that work becomes a large, regular part of your job: not a favor squeezed in on Thursdays, but something you're planned for, reviewed on, and known for.

This article is about the next step after [the first conversation with your manager](info:manager-conversation) and [the first fix](info:proposals): asking to move about half your work to the new area for a quarter, with a plan, evidence, and a sponsor. It's the middle of the internal route. If it works, it often leads to a change of role; if your company has no path, it tells you that clearly, and it's the moment to start a parallel search.

## Why half, and why a quarter

Half is enough to change what you're known for: you'll be in the other team's design reviews, on its channel, and eventually in its on-call rotation. It's also small enough that your current team keeps you, which makes it far easier for your manager to say yes than a full move.

A quarter is long enough to finish something meaningful and short enough to review honestly. At the end, there's a natural decision point: make it permanent, adjust, or stop.

## The stronger case

The page you prepared for the first conversation is the starting point. By now it should be much stronger:

1. **What I've shipped and measured.** The work fix with its before and after, and who reviewed it. Then your strongest projects: the scheduler's crash and load tests, the ledger, the returns agent's evals, whatever is most relevant to the team.
2. **What I can do independently now.** Design a service with idempotency and failure handling, find and fix slow queries, deploy and observe a service, review a change for security problems. Only what you can back up.
3. **The proposal.** "For next quarter, I'd like about half of my capacity on [the new area], on these two projects, with this reviewer, toward these goals." Name the projects, the metrics, and how your current commitments stay covered.
4. **The value to the team.** You understand both sides, so you can remove the friction between them: for Asha, the slow screens, the client-side joins, and the endpoints nobody wants to change; for a QA engineer moving toward reliability, the flaky suite and the alerts nobody trusts. Your first fix is the proof.
5. **A review date.**

## Choose the two projects

Pick two projects that do different jobs:

- **One that builds on your first win.** If you fixed the orders endpoint, take on the next problem in the same service: the checkout error responses, or the polling on the tracking page. You already know the code and the people, so you'll deliver quickly.
- **One that stretches you, safely.** Something that takes you into new ground with a reviewer close by: joining the on-call shadow rotation and owning a runbook, adding load tests to CI for one service, or building a small AI feature, like a [triage step](https://balaji1202.github.io/aiengineering.info/triage-plan.html) for support tickets that drafts but never sends.

For each, write a goal you could check at the end of the quarter: "p95 on checkout errors under X", "the on-call runbook for the orders service reviewed and used in one real incident", "load test runs on every merge to main".

## Protect your current commitments

Nothing undermines a shift like a dropped promise on the team you're half-leaving. Make it easy for your manager to trust that your current work is covered:

- **Name what you'll still own**, and what you'll hand over, to whom.
- **Put a cap on it**: which days or what share of each sprint goes to which side, and stick to it visibly.
- **Raise conflicts early.** When a deadline on your current team and a task in the new area collide, tell both sides the same day, and let your manager decide rather than quietly working evenings.

## Make the shift visible

Work that half your manager can't see is work they can't argue for. Send a short weekly note, five lines at most. Asha's looks like this:

```text
Backend, week of 3 Feb
- Shipped: checkout now returns error codes (card_expired, out_of_stock,
  address_invalid); frontend shows specific messages. Errors reported as
  "something went wrong" down from [N] to [M] per day.
- In progress: orders runbook draft, reviewed by Sam on Thursday.
- Next: first on-call shadow shift on the 12th.
- Frontend: checkout redesign on track for the 20th.
```

Keep your [evidence file](info:evidence-file) current at the same rhythm. By the end of the quarter, the weekly notes and the evidence file together are the review you'd otherwise have to write from memory.

## The review date

At the review, bring:

- the goals you agreed, and what happened to each, with numbers;
- what reviewers and the other team said about your work (ask them beforehand);
- what you'd do next quarter;
- and a clear ask: make it permanent, increase it, or move to the other team.

Then hold the review the way you held the first conversation: lead with the value, listen for constraints, agree on a next step with a date, and follow up in writing.

## When it stalls

Shifts usually stall in one of three ways, and each has its own signal:

- **Creep.** A deadline on your current team arrives, and the "half" quietly becomes a tenth. Signal: your weekly note has nothing in "Shipped" for two weeks. Raise it immediately, with your manager, as a planning problem, not a complaint.
- **No reviewer.** Your reviewer gets busy or leaves, and your work in the new area stops being reviewed. Signal: pull requests waiting days. Ask your manager or the other team's lead for a named replacement.
- **A vague "later".** The review date passes, and the answer is "let's see after the reorganization". Signal: no date for the next decision. Ask what would change the answer, and decide privately how long you'll wait.

## Keep a parallel plan

Even if the answer is a clear yes, keep a quiet parallel plan: your resume and portfolio current, and a few conversations with people at other companies each quarter. Plans stall, managers change, and reorganizations happen. A live set of options keeps you in control, and tells you what your new skills are worth. If the internal path closes, Part 2 of this guide, starting with [the job search as a system](info:job-search-system), is the next step.

## Summary

- Aim for about half your capacity on the new area for a quarter: enough to change what you're known for, small enough to approve.
- Bring a stronger one-page case: shipped work with numbers, what you can do independently, the proposal, the value to the team, and a review date.
- Choose two projects: one building on your first win, one stretching you with a reviewer close by. Give each a checkable goal.
- Protect your current commitments with named ownership, a visible cap, and early warnings.
- Send a short weekly note, and keep the evidence file current.
- Watch for creep from your current work, a missing reviewer, and a vague "later"; act on each early.
- Keep a parallel plan, even when the answer is yes.
