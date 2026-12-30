# About this guide

You can build things now that you couldn't build a year ago. You've written a durable job scheduler and a double-entry ledger, and perhaps a Raft key-value store that survives crashes and partitions. You've put a model to work in a ticket triage pipeline and built a returns agent with approvals, checkpoints, and evals. None of that changes your job title by itself.

This guide is about the step after the work: turning what you built into a role you want. It covers the evidence, the resume and portfolio, the interviews, the offer, and the first months in the new role. It's for any engineer changing role or level: moving to a different kind of work, a different team, or the next level up.

## How it fits with the other sites

career.info is one of a set of tutorials by the same author. [The path](https://balaji1202.github.io/productengineering.info/the-path.html) shows how they fit together over about three years; this guide comes in whenever you're ready to show your work or change roles. The three you'll draw on most here:

- [java.info](https://balaji1202.github.io/java.info/) teaches Java, Spring Boot, databases, Docker, and CI. It's where you learned the language most of the projects use.
- [systemsengineering.info](https://balaji1202.github.io/systemsengineering.info/) teaches how servers, databases, and distributed systems really work. Its projects are the ones this guide uses most: the [durable task scheduler](https://balaji1202.github.io/systemsengineering.info/capstone-rfc.html), the [ledger](https://balaji1202.github.io/systemsengineering.info/ledger.html), and, if you took the optional deep dive, the [Raft key-value store](https://balaji1202.github.io/systemsengineering.info/raft-kv-store.html).
- [aiengineering.info](https://balaji1202.github.io/aiengineering.info/) teaches LLM APIs, retrieval, agents, and evals. Its projects are the [triage pipeline](https://balaji1202.github.io/aiengineering.info/triage-plan.html) and the [returns agent](https://balaji1202.github.io/aiengineering.info/agent-plan.html).

Two more round out the set: [productengineering.info](https://balaji1202.github.io/productengineering.info/) teaches turning business problems into AI products and owning their outcomes, and [codingwithagents.info](https://balaji1202.github.io/codingwithagents.info/) teaches working with AI coding agents. Their projects are good evidence too.

The sibling tutorials teach you to do the work. This one teaches you to show it, to be tested on it, and to be paid and promoted for it. It assumes you've done at least some of the projects, because almost every task here asks you to use your own results.

```smart header="System design lives next door"
Designing systems is a skill, and systemsengineering.info teaches it: [the design conversation](https://balaji1202.github.io/systemsengineering.info/design-conversation.html), [estimation](https://balaji1202.github.io/systemsengineering.info/estimation.html), and a dozen classic and AI designs, each with an interview-length version. This guide covers the round itself: how it's run, how it's scored, and how to practice it, in [the system design round](info:system-design-round).
```

## What's in it

The guide has three parts.

1. **Proving your work.** An evidence file of what you built and measured, claims that survive a skeptical question, a resume, a portfolio a stranger can verify, technical writing, and an online presence.
2. **Interviewing.** Running a search as a system you can measure, then every round: recruiter and technical screens, coding, system design, deep dives on your own projects, operations, behavioral rounds, and take-homes. Then practice and feedback.
3. **Offers and growth.** Reading, negotiating, and choosing offers. And the internal route: finding a problem at your current job in the area you want to move into, proposing a fix, talking to your manager, shifting your work, transferring, being promoted, and your first 90 days in a new role.

Each article is short, introduces one idea, and ends with a summary. Most end with tasks. Unlike the sibling tutorials, the tasks here are rarely code: they're things you write (a bullet, a script, a one-page case) or do (ask for a review, rehearse a call). Every task has an example solution. Read it after you've written your own, and treat it as one good answer, not the answer.

## Which door?

There are two ways into a new role, and the assets you need are the same for both.

- **The internal move.** You take on a growing share of the work you want at your current company, and eventually change role, team, or level. Your employer already knows you're reliable and values your context, so this is often the path with the least friction. It depends on budgets, managers, and timing.
- **The external move.** You apply for the role you want at other companies. It tests what your new skills are worth on the market, and it doesn't depend on one manager's answer.

**Both at once** is usually the best answer. An internal conversation can create the move with the least risk, while a quiet external search keeps your options open and tells you where you stand.

You don't need to read the guide in order, but the parts do build on each other:

- Everyone should start with Part 1. The evidence file and the claims are inputs to everything else.
- For the internal route, read [Growing at work](info:find-a-problem) next. It starts with finding a problem at your current job, and it can start long before you have a polished resume.
- For the external route, continue with Part 2, then the offer articles in Part 3.

```smart header="Start the internal route early"
The articles on finding a problem, writing a proposal, and talking to your manager don't need finished projects. If you're still working through the sibling projects, you can start them now: the first fix you ship at work in your target area becomes the strongest evidence you have.
```

## An honest note

Every example in the sibling tutorials could be run and checked. Hiring outcomes can't. What this guide offers is a structured, widely used way of presenting engineering work and preparing for decisions, built on the evidence you collected. It has no data on what a given recruiter, company, or committee will do.

So, three rules run through every article:

- **No invented statistics.** You won't find salary figures, response rates, or "recruiters spend N seconds" claims here. They change by country, year, and company, and most published ones can't be checked. When you need market facts, get them from several current sources for your location.
- **Your numbers, not the book's.** The projects in the sibling tutorials print real results, measured on the author's machine. On a resume or in an interview you can only defend numbers you produced yourself. Rerun the experiments and use what you get.
- **Advice on money is general.** Compensation, tax, equity, and employment law depend on where you live. The offer articles explain what to ask and how to compare; for your situation, check with a qualified professional.

Where examples need a number, they put a placeholder in square brackets, like `p99 [331 → 116] ms`. Replace it with your own measurement.

## Your career folder

The tasks in this guide produce documents you'll keep using: during the search, in interviews, at your next review. Keep them in one place. A private Git repository works well, because you'll revise everything and want to see what changed:

```text
career/
  evidence.md     the raw record of what you built, measured, and shipped
  claims.md       short statements with a number, a method, and limits
  resume.md       the master resume, with everything
  stories.md      situations, choices, results, and mistakes, for interviews
  pipeline.md     companies, contacts, stages, and dates
```

Plain Markdown is enough. You'll fill in `evidence.md` and `claims.md` in the next two articles, the resume in the section after, and the rest as you go.

```warn header="Keep it private"
This folder will hold names, internal details from your job, and eventually offers. Keep the repository private, and never paste employer-confidential numbers into anything you might publish later.
```

## Summary

- The sibling tutorials teach the work; this guide teaches how to prove it, be interviewed on it, and grow with it.
- There are two doors, internal and external, and the same assets serve both. Running both at once is usually best.
- Start with Part 1. Start the internal route early if you can.
- No invented market statistics; use your own reproducible numbers; treat money advice as general and location-dependent.
- Keep your working documents in a private `career/` folder.
