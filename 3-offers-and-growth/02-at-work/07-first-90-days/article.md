# The first 90 days

A new service goes to production in stages: deploy carefully, watch it, then increase the load. Your first 90 days in a new role work the same way. Learn with a small blast radius, build trust, then take on larger scope.

As someone who's just changed direction, you have one extra job: showing that the move was a good bet while you're still learning the stack. Whether you got here through [a transfer](info:internal-transfer) or [an offer](info:deciding), the first three months set how people see you for a long time. This article is a plan for them.

## Days 1 to 30: learn

- **Ship a small change to production in the first week or two.** A log message, a test, a documentation fix. The point is to learn the whole delivery path: build, review, deploy, verify.
- **Read the architecture documents, the recent postmortems, and the on-call runbooks.** Postmortems are the fastest way to learn how a system really fails.
- **Shadow on-call** before you take a shift.
- **Meet each teammate.** Ask: "What do you wish new people knew?" and "What's the most confusing part of the system?"
- **Keep a learning log**: terms, systems, and questions, with a few minutes each day to look things up or ask.
- **Agree on expectations with your manager, in writing.** What does success look like at 30, 60, and 90 days?

```smart header="Ask early"
In your first weeks, nobody expects you to know how anything works, and every question is welcome. That window closes faster than you'd think: a question that's natural in week two feels awkward in month four. Ask everything now, and write the answers in your learning log.
```

## Days 30 to 60: contribute

- **Take a well-bounded project with a visible outcome.** Something you can finish in a few weeks, that someone will notice.
- **Write a short design document before you build**, and invite review. It exposes your assumptions to people who know the system's history, before you've built on a misunderstanding. It's also how the team learns how you think.
- **Fix a pain point you noticed**: a flaky test, a missing dashboard, a runbook that didn't match reality during your shadow shift. New people see these clearly; after a few months, you'll stop noticing them.
- **Ask for feedback at the end of the first month**, and act on it visibly.

## Days 60 to 90: own

- **Own a component or small system end to end**: its alerts, dashboards, runbook, and on-call.
- **Take your first on-call shifts**, with a backup.
- **Share what you learned**: a short internal talk or document. "What I learned joining the platform team" is genuinely useful to the next person who joins.
- **Propose a plan for your area** for the next quarter, with your manager.

## The view from your old seat

You arrive having seen the team's systems from the outside, and you notice things its members have stopped seeing. Asha, joining a backend team from the frontend, sees inconsistent error shapes and contracts that force clients into awkward workarounds. A QA engineer joining an SRE team sees which alerts the test environments already trip, and which failures nobody writes a test for. That's valuable. Offer small, concrete improvements, with evidence from where you used to sit.

Do it as a collaborator, not a critic. Pair with the owner of the system; don't lecture the team about how its users suffer. The same approach that worked when you [found your first problem](info:find-a-problem) works here: describe symptoms with numbers, and ask before proposing.

## Traps for a new senior engineer

- **Proposing a rewrite before you understand the history.** Most strange designs have a reason. Find it first.
- **Pretending to know.** It's tempting when you were senior in your old area. It's also obvious, and it stops people from explaining things you need to know.
- **Not asking for feedback**, and finding out at your first review that something was wrong for months.
- **Working alone on a long project** instead of shipping small pieces others can see.
- **Comparing everything to your old team.** "At my last job we..." once is useful context. Every week, it's tiresome.

## The day-90 review

At day 90, write a one-page review for yourself and share it with your manager:

- **What I own.**
- **What I shipped**, with numbers.
- **What I learned.**
- **Where I'm still weak.**
- **My plan for the next 90 days.**

This is also the first entry of a new [evidence file](info:evidence-file) for the new role. Keep it going, and the next promotion, the next move, and the next interview will be much easier than this one was.

## Summary

- Treat the first 90 days like a careful rollout: learn, then contribute, then own.
- Days 1 to 30: ship something small early, read the postmortems and runbooks, shadow on-call, meet everyone, keep a learning log, and agree on expectations in writing.
- Days 30 to 60: a bounded project with a design document first, a pain-point fix, and feedback at one month.
- Days 60 to 90: own a component end to end, take on-call with a backup, share what you learned, and plan the next quarter.
- Use what you saw from your old seat as a collaborator, with evidence, not as a critic.
- Avoid early rewrites, pretending to know, working alone, and constant comparisons.
- Write a day-90 review, and start a new evidence file.
