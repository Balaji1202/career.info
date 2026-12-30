# Take-homes and pair programming

You pair with colleagues and review pull requests every week, so these formats suit you: they reward collaboration and readable code more than puzzle speed. The risks are different from a timed coding round. Take-homes consume unpaid time and invite overbuilding. Pairing and live debugging expose habits you can hide when you work alone, like writing sixty lines before running anything.

## The take-home

A take-home is a small project you build on your own time: a service with a few endpoints, a bug fix in a provided codebase, or, for AI roles, often a small retrieval or agent feature over data they give you. Usually it's followed by a review session where you walk an interviewer through it.

**Clarify before you start,** in writing:

- What's the time limit? Is it a guideline or a hard cap?
- What do they value most: correctness, tests, design, the write-up?
- Which languages and libraries are allowed?
- Are AI coding assistants allowed? If so, should you note where you used them?
- For AI take-homes: which model and API key should you use, and is there a spending limit?

**Stay inside the time limit.** Hand in the smaller, correct, tested thing with a README of trade-offs rather than a bigger, unfinished one. Showing judgment about what to leave out is a strength, and the README is where you show it.

**What stands out:**

- A clear structure and small, readable code.
- Input validation and consistent errors.
- Tests of the behavior that matters, including at least one failure case.
- One command to run it (and one to run the tests).
- Timeouts, retries and idempotency where the problem calls for them.
- A README with how to run it, the design decisions, what you skipped and why, and what you'd do next.
- No unnecessary frameworks.

### AI take-homes

An applied AI take-home ("build a question-answering service over these documents", "build an agent that books meetings using these tools") adds a few expectations that set strong submissions apart:

- **Measure it.** Include a small eval set, even twenty to fifty cases, with a script that runs it and the results in the README. Most submissions say "it works well"; a few show how well and where it fails ([A first eval](https://balaji1202.github.io/aiengineering.info/first-eval.html)).
- **Show the failures.** A short list of cases where it gets things wrong, with your explanation, is more convincing than a perfect-looking demo.
- **Report cost and latency** per request from your runs ([Cost](https://balaji1202.github.io/aiengineering.info/cost.html)).
- **Handle the model's failure modes:** retries on rate limits, timeouts, malformed output ([Output repair](https://balaji1202.github.io/aiengineering.info/output-repair.html)).
- **Treat inputs as untrusted** if documents or user text reach the prompt.
- **Keep the API key in an environment variable,** with a `.env.example`, and never commit the key.

```warn header="Follow their rules on AI assistance"
If the company says not to use AI tools for the core logic, don't. If they allow it, you still need to understand and be able to defend every line, because the review session will ask why it's written that way. When in doubt, ask, and note your usage in the README.
```

**Declining is fair.** An open-ended, multi-day take-home is a big ask on top of a job. It's reasonable to say so politely and offer a time-boxed version or a live session instead. Some companies will accept; some won't, and that tells you something about how they value people's time.

### The review session

Expect to walk through the code, explain decisions, and extend it live: "add pagination", "what if the documents were a hundred times bigger?". Reread your own code the day before; it's surprisingly easy to forget why you made a choice a week ago. Prepare the two or three things you'd most like to improve and say them before they're pointed out.

## Pair programming

In a pairing round you work with an interviewer on a problem or in an existing codebase. **The collaboration is the test.**

- **Narrate your reasoning** so your partner can follow and contribute.
- **Start with a plan,** then make the smallest working step, run it, and continue.
- **Welcome hints** and treat the interviewer as a colleague. "Good idea, let's try that" is a fine thing to say.
- **Use your tools fluently:** terminal, debugger, test runner, version control. Fluency with tools is a signal of real experience.
- **Say when you don't know a library,** and look at its documentation the way you would at work.

## Live debugging

You're given a program with a bug, or a failing test, and asked to find and fix it. The method is the same as in [Operations interviews](info:operations-interviews), scaled down:

1. **Reproduce** the failure first.
2. **Narrow it down** with bisection, logging or a debugger.
3. **Form a hypothesis** and say it out loud.
4. **Test it** with the cheapest check.
5. **Fix it,** and add a regression test that would have caught it.

## Run the code early

Don't write sixty lines before the first run. Interviewers watch how fast your feedback loop is. A tiny runnable skeleton in the first five minutes, extended step by step, is one of the strongest signals you can give in any live format.

## Before any live round

Check your setup the day before: editor and language toolchain, test runner, a clean terminal with a readable font size, internet connection, a quiet room, and a plan if screen sharing fails (a phone number, a second device). If the company uses its own environment, ask for access in advance and try it.

## What goes wrong

- **Overbuilding** the take-home with frameworks and no tests.
- **Going over the time limit** without saying so.
- **"It works well"** with no evidence, in an AI take-home.
- **A committed API key.**
- **Silence** while pairing or debugging.
- **Fighting an unfamiliar tool** you could have tried in advance.

## Summary

- Clarify scope, time limit, values and AI-tool rules in writing before starting a take-home.
- Deliver a smaller, correct, tested solution with a README of decisions, omissions and next steps.
- In AI take-homes, include a small eval with results, show failures, report cost and latency, and keep keys out of the repository.
- It's fair to decline open-ended multi-day take-homes and propose a time-boxed alternative.
- In pairing and live debugging, narrate, run code early, reproduce before fixing, and add a regression test.
