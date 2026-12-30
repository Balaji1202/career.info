# Debriefs

After a production incident you write a postmortem: the timeline, the causes, the actions, and no blame. An interview that went badly is an incident with a smaller blast radius, and one that went well is a release worth understanding. Either way, the details that make the notes useful fade within hours.

So write a debrief after every interview and every mock, **within a couple of hours**, while you still remember the questions and what you were thinking.

## The debrief template

Keep it as a document you copy for each interview:

```text
Company / stage / format:      Larchmere, technical screen, 60 min CoderPad
Interviewer (role):            Senior engineer, AI platform team
Date:                          2027-02-11

Questions asked (as close to verbatim as possible):
  1. Token-bucket limiter for model API calls, shared across instances
  2. Follow-up: how would you test refill without sleeping?

What went well (specific moments):
  - Asked about concurrency and sharing across instances before coding
  - Clean first version running at minute 22

Where I struggled (specific moments, and why: knowledge, nerves, process, time):
  - Froze on the Redis version: didn't know how to make check-and-decrement atomic (knowledge)
  - Didn't test until the interviewer asked (process)

What I'd say or do differently:
  - "I'd do the check and decrement in one Lua script, or with a single atomic command"

Action items:
  - Study atomic operations in Redis; implement the shared limiter (2 hours)
  - Add "write the tests before saying I'm done" to my interview checklist

Signals about the team:
  - Interviewer said evals are "on the roadmap": none today
  - Would I want this job? Probably, but ask about evals in the next round
```

The last section matters as much as the rest. Every interview is also your chance to evaluate them, and the notes feed [Team due diligence](info:team-due-diligence).

## Separating skill from noise

Single outcomes are noisy. You may have been rejected because the interviewer was having a bad day, a stronger internal candidate appeared, the headcount was frozen, or the role was re-leveled. None of that is about your skill, and you usually won't be told.

So don't change your preparation after one bad interview. Look for **patterns across three or more** debriefs:

- always stumbling on concurrency follow-ups,
- always running out of time before failure modes in design rounds,
- always weak on "why this company",
- always losing the thread in behavioral answers after the first follow-up.

Patterns are signal, and patterns are fixable: each one becomes a focused drill for the next week. If you have no pattern, keep going; your preparation is probably fine and the rejections are noise.

## Asking for feedback

After a rejection, one short, polite request is reasonable:

> Thank you for letting me know, and for your time. If there's any feedback that would help me improve, I'd really appreciate it.

Many companies won't give feedback, often for legal reasons. Some will give something generic, and occasionally you'll get something specific and useful. Whatever you get, thank them and don't argue with it. Treat it as one more data point for your pattern-finding, not a verdict.

## The weekly review

Once a week, at a fixed time, spend thirty minutes on the whole pipeline. It's the same review as in [the pipeline](info:pipeline), with the debriefs added:

1. Update the funnel counts and your one number.
2. Read the week's debriefs and look for a pattern.
3. Choose **one** thing to improve next week, and a specific drill for it.
4. Do or reschedule all due next actions; send follow-ups.
5. Compare hours spent with hours planned, and check how you're feeling.

One thing per week, not five. If you change everything at once you can't tell what helped.

## The emotional side

Some interviews will feel bad afterwards, even ones that went fine. Write the debrief anyway; it turns a vague bad feeling into a short list of specific things, which is easier to deal with. Then do something unrelated. [Resilience](info:resilience) covers how to keep a long search sustainable.

## What goes wrong

- **No notes** until you've forgotten the questions.
- **Studying everything** instead of the pattern.
- **Treating one bad day** as proof you're not good enough.
- **Skipping the weekly review** in busy weeks, which is exactly when it matters.
- **Arguing with feedback.**

## Summary

- Debrief every interview and mock within a couple of hours: questions, what went well, where you struggled and why, what you'd change, actions, and signals about the team.
- Single outcomes are noisy; act on patterns across three or more debriefs.
- Ask once, politely, for feedback; thank them whatever you get, and never argue.
- Review the pipeline weekly and choose one improvement, with one drill, per week.
