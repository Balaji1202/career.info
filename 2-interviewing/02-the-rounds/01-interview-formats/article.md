# Interview formats

Interviews for applied AI, backend, and platform roles use a small, predictable set of formats. Knowing the format changes how you prepare, because each one rewards different skills.

This article lists the formats you're likely to meet, what each rewards, and how to turn a recruiter's description of a loop into a preparation plan. The rest of this section takes the formats one at a time.

```smart header="Ask, don't guess"
Companies vary widely and change their processes often; nothing here describes a specific employer. Ask the recruiter for the exact stages, how long each is, what each evaluates, and what tools you can use (language, editor, AI assistants). Most recruiters are happy to tell you, because prepared candidates make better use of their interviewers' time.
```

## The common formats

1. **Recruiter screen** (20 to 30 minutes): motivation, background, level, compensation expectations, logistics. See [The recruiter screen](info:recruiter-screen).
2. **Hiring manager conversation:** your experience, scope, impact and how you work, with some behavioral questions.
3. **Coding interview** (45 to 60 minutes): one or two problems in a shared editor. For these roles the problems are often practical: an LRU cache, a rate limiter, a log aggregator, a worker pool, a retry wrapper. See [The technical screen](info:technical-screen).
4. **System design** (45 to 60 minutes): design a system with an interviewer, either a classic one (a URL shortener, a notification service) or an AI one (a support assistant with retrieval, an agent that takes actions). See [The system design round](info:system-design-round).
5. **Project deep dive:** an interviewer picks a project from your resume and keeps asking "why?". See [Project deep dives](info:project-deep-dives).
6. **Operations or debugging round:** given logs, dashboards or a misbehaving service, find the cause; or talk through an incident. See [Operations interviews](info:operations-interviews).
7. **Take-home or practical build:** a small service, a bug fix in an existing codebase, or for AI roles often a small retrieval or agent feature with an eval. See [Take-homes](info:take-homes).
8. **Pair programming or live debugging:** work with an interviewer in a real codebase. Also in [Take-homes](info:take-homes).
9. **SQL and data round:** joins, aggregations, window functions, schema design, reading a query plan.
10. **Code review exercise:** review a pull request with planted problems: a race condition, an N+1 query, missing validation, a prompt that concatenates untrusted input into instructions.
11. **Behavioral and values:** see [The story bank](info:story-bank) and [Behavioral rounds](info:behavioral-rounds).
12. **Team match or reverse interview:** you evaluate them. See [Team due diligence](info:team-due-diligence).

## Formats specific to AI roles

Applied AI roles add a few variations on these. Not every company uses them, but they're worth recognizing:

- **LLM system design.** A system design round where a model is a component: a retrieval-based support bot, a document search, an agent that issues refunds, an LLM gateway. On top of the usual questions you'll be asked about quality, evals, cost, latency and safety.
- **Eval design.** "We've built this feature. How would you know it works, and how would you know a change made it worse?" Sometimes a standalone round, often a deep dive inside the design round.
- **Prompt or agent debugging.** You're given a prompt, some traces, and a failure ("the agent loops", "it answers from the wrong document") and asked to find the cause.
- **AI-assisted coding.** You're allowed, or expected, to use an AI coding assistant. The interviewer watches how you specify the task, review the output, catch its mistakes, and test it. Your judgment is the thing being scored, not your typing.
- **Applied take-home.** Build a small RAG feature or tool-using agent over provided data, and report how well it works.

## What each format rewards

| Format | What matters most | Where you prepared |
|---|---|---|
| Coding | Clean, tested code; talking through trade-offs | [java.info](https://balaji1202.github.io/java.info/), [Coding practice](info:coding-practice) |
| Practical build | Production habits: validation, errors, tests, a README | Projects in the sibling guides |
| System design | Requirements, estimation, trade-offs, failure thinking | [systemsengineering.info, Part 3](https://balaji1202.github.io/systemsengineering.info/design-conversation.html) |
| LLM design and evals | Measuring quality, cost, latency; safe tool use | [aiengineering.info](https://balaji1202.github.io/aiengineering.info/) |
| Debugging and operations | Hypotheses and cheap measurements | Load tests, profiling and incident drills in systemsengineering.info |
| SQL | Joins, windows, plans, indexes | systemsengineering.info, Part 1 |
| Code review | Spotting races, injection, N+1, leaks | All three |
| Behavioral | Specific, honest stories | [The story bank](info:story-bank) |

## Turning a loop into a plan

When a recruiter describes the loop, write it down and make a short preparation plan per round. For example, if the recruiter says:

> "After this call there's a 60-minute technical screen in CoderPad, any language. Then a virtual onsite: an LLM system design round, a coding round, a deep dive on a project of your choice, and a behavioral round with the hiring manager."

your plan might be:

| Round | Preparation |
|---|---|
| Technical screen | Three timed practice problems in Java, in a plain editor without autocomplete |
| LLM system design | Two timed designs aloud: a RAG support bot and an action agent; review evals and cost |
| Coding | Same practice as the screen, plus one concurrency problem |
| Project deep dive | One-page brief for the returns agent; fifteen "why?" questions from a friend |
| Behavioral | Map the story bank to their values page; rehearse the failure story |

Ask a follow-up if anything is vague: "In the design round, will I be expected to go into evaluation in depth?" or "Can I use an AI assistant in the coding round?"

## Questions you'll ask them

Almost every round ends with "Do you have any questions for me?" Prepare a few for each interviewer, about the team, how decisions are made, on-call, how they evaluate model changes, and what success looks like. [Team due diligence](info:team-due-diligence) has a full list and tells you how to read the answers.

## Summary

- Ask the recruiter for every stage, its length, what it evaluates and what tools are allowed.
- The common formats are recruiter screen, hiring manager, coding, system design, project deep dive, operations, take-home, pair programming, SQL, code review, behavioral and reverse interview.
- AI roles add LLM system design, eval design, prompt and agent debugging, AI-assisted coding and applied take-homes.
- Each format rewards something different; turn the loop description into a short preparation plan per round.
- Prepare questions for every interviewer.
