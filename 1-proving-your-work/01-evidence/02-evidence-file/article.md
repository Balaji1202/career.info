# The evidence file

A job queue that survives crashes and one that loses jobs look the same from the outside. Both accept work, both run it, both pass a demo. The difference shows only when someone kills a worker mid-job and checks what happened. Most engineering work is like this: real, and invisible until someone looks. Your new skills change your career only when other people can quickly see them and trust them.

That's what this part of the guide is about: packaging. It's less exciting than Raft or Postgres internals, and it's where many strong engineers lose opportunities. It starts with a plain document: the evidence file.

## What decision-makers look for

Picture a hiring manager, or your own manager's manager, reading the profile of someone who wants a role they haven't held yet: a different kind of work, or the next level up. Whether they say so or not, they're asking six questions:

1. **Is the new depth real?** Evidence of building and operating things, not courses completed.
2. **Can they work independently on ambiguous problems?** Stories where you owned something from a vague start to a result.
3. **Do they understand reliability, security, and cost?** Specifics, not buzzwords.
4. **Do they communicate clearly?** The resume, the README, and the design documents are direct samples.
5. **Will they learn quickly?** The trajectory itself, and how you talk about what you don't know yet.
6. **Is the career change a risk?** Show the work, the measurements, the reviews, and a clear reason for the switch.

Everything in Part 1 exists to answer these six questions with evidence a stranger can check.

## What your current role brings

Every move starts from somewhere, and the starting point gives you a view that most people already in the target role don't have:

- Asha, a frontend engineer moving to backend, has built the clients that call the APIs. She can reason about both ends of the wire: latency a user feels, payload design, and the error states a screen has to handle.
- Noor, a QA engineer moving to backend, has spent years finding how systems fail. She writes tests for the failure first.
- Ravi, a data engineer moving to AI engineering, knows what messy data does downstream. He builds evals that catch it.

Don't hide your current role or apologize for it. Name what it taught you that the new role needs, in one sentence. The interviewer's worry is that you're starting from zero. You're not; you're taking the next step from a place many people in the role have never stood.

## The packaging stack

Your evidence flows through a few layers, each built from the one before it.

![From evidence file to claims to resume, portfolio, writing, stories, and presence](evidence-file-packaging.svg)

1. **The evidence file** is the raw record: everything you built, measured, shipped, or reviewed.
2. **Claims** are short statements distilled from it, each with a number, a method, and its limits. That's [the next article](info:defensible-claims).
3. **Everything public** is built from the claims: the resume, the portfolio, articles, interview stories, and your profiles.

The layering matters. If a resume bullet has no claim behind it, and the claim has no evidence behind it, the first follow-up question in an interview finds the hole.

## What goes in the evidence file

The evidence file is `career/evidence.md`. It's a log, not a showcase: dated, complete, and boring. Each entry has the same fields:

- **Date** and **project**.
- **What I did**, in one or two sentences, in the first person.
- **How I checked it**: the test, the experiment, the review.
- **Numbers**, with their conditions: the load, the data size, the machine, the percentile.
- **Artifacts**: links to the commit, the test output, the dashboard screenshot, the design document.
- **Who saw it**: a reviewer, a user, a team.

Here are three entries from someone working through the sibling tutorials:

```text
2026-05-14  Ledger (systemsengineering.info)
  Did:      Double-entry ledger with an idempotent transfer API in Java and PostgreSQL.
  Checked:  Concurrent stress test, [N] transfers from [T] threads; a naive version
            without row locks, same test, for comparison.
  Numbers:  Naive: total drifted by [X] after [N] transfers. Mine: total exact in [R] runs.
            Laptop, PostgreSQL 18 in Docker.
  Links:    repo/ledger, test StressTest.java, output in docs/stress-run.txt
  Seen by:  nobody yet

2026-07-02  Durable task scheduler, load test
  Did:      Found the bottleneck at the knee of the load curve and fixed the claim query.
  Checked:  Open-loop load test before and after, same machine, same data.
  Numbers:  p99 [X] ms -> [Y] ms at [R] req/s, [N] queued jobs.
  Links:    docs/performance.md, load-test script, Grafana screenshots
  Seen by:  posted in my team's #backend channel; [name] reviewed the fix

2026-11-20  Triage pipeline eval (aiengineering.info)
  Did:      Built a [24]-case eval set, scored fields in code and replies with a judge.
  Checked:  Ran the suite, sorted every failure into spec gap, ambiguous label,
            or model error; fixed the spec gaps and re-ran.
  Numbers:  Category accuracy [A] -> [B] after the prompt fix; [k] replies still
            flagged by the judge.
  Links:    repo/triage, eval report HTML, PROMPT_VERSION history
  Seen by:  nobody yet
```

Notice the numbers in square brackets. These are placeholders; your entries have whatever you measured.

```smart header="Seen by: nobody yet"
That field is a reminder, not a judgment. Evidence that one other person has looked at is far stronger than evidence nobody has. When an entry says "nobody yet", that's a cheap thing to fix: ask a colleague to review it, post it in a team channel, or write it up.
```

## Where to find it

If you've done the sibling projects, you have more evidence than you think. Go through each repository and look for these:

| Project | Evidence it can give you |
|---|---|
| [Durable task scheduler](https://balaji1202.github.io/systemsengineering.info/capstone-rfc.html) | The RFC; `kill -9` and freeze tests showing no lost or duplicated jobs; the [load test](https://balaji1202.github.io/systemsengineering.info/load-test.html) before and after; RED dashboards |
| [Ledger](https://balaji1202.github.io/systemsengineering.info/ledger.html) | The concurrent-transfer stress test against a naive version; crash recovery |
| [Raft key-value store](https://balaji1202.github.io/systemsengineering.info/raft-kv-store.html) | [Fault-injection](https://balaji1202.github.io/systemsengineering.info/fault-injection.html) runs with crashes and partitions; the bugs they found; which safety rule each test protects |
| [Outbox pipeline](https://balaji1202.github.io/systemsengineering.info/outbox.html) | Injected relay crashes with no lost events and idempotent consumers |
| [Sandbox runner](https://balaji1202.github.io/systemsengineering.info/sandbox-runner.html) | The attack suite, and which control stopped each attack |
| [Performance investigation](https://balaji1202.github.io/systemsengineering.info/performance-investigation.html) | A profile, the hypothesis it overturned, and a measured fix |
| [Triage pipeline](https://balaji1202.github.io/aiengineering.info/triage-eval.html) | The eval set, the failure analysis, and the before-and-after of each fix |
| [Returns agent](https://balaji1202.github.io/aiengineering.info/agent-ship.html) | Evals in CI, a caught regression, idempotent side effects under crash replay, the approval step |

Don't stop at the side projects. Work counts, often more: tickets you shipped, incidents you helped with, a design document you wrote or reviewed, a dashboard you added, a slow endpoint you fixed. Your current job is the only place you can get evidence of "shipped to real users", which is the strongest kind there is.

## Rerun, don't copy

The sibling tutorials show real output, measured on the author's machine. Those numbers are not yours.

```warn header="Never put the book's numbers on your resume"
You can only defend numbers you produced and can reproduce. An interviewer who asks "how did you measure that?" will find out in one question whether you did. If you have only the tutorial's numbers for an experiment, rerun it and record what you get, with your conditions.
```

Rerunning has a second benefit. Your numbers will differ, sometimes a lot, and working out why is exactly the kind of thing interviewers want to hear about.

## Keep it going

The evidence file is most useful when it's current. Details fade fast: in three months you won't remember the data size, which percentile you measured, or who reviewed the fix. Two habits keep it alive:

- **Add an entry when you finish something**, while the terminal output is still on your screen. Two minutes.
- **Review it every week or two.** Fill in missing links, update "seen by", and note anything you haven't written down.

The file is also useful long after the job search. It's the raw material for your self-review, your [promotion packet](info:promotion-packets), and the "tell me about a time" questions in every interview you'll ever have.

## Summary

- Work changes your career only when others can see it and trust it; packaging is part of the job.
- Decision-makers ask whether your depth is real, whether you work independently, whether you understand reliability, security, and cost, whether you communicate well, how fast you learn, and whether the change is a risk.
- Your current role is an asset: name what it taught you that the new role needs.
- The evidence file is a dated log: what you did, how you checked it, the numbers with conditions, links, and who saw it.
- Use your own reruns, never the tutorials' numbers. Keep the file current.
