# Mock interviews

You wouldn't ship a feature you had never run. An interview answer is a performance: pacing, structure and clarity are skills that only improve by rehearsing out loud, under time pressure, with someone watching. Reading about system design and answering a design question aloud in forty-five minutes are different skills, and only the second is tested.

This article sets up three kinds of mock: a design mock graded against a rubric, a harder variant that forces depth and introduces surprises, and a mock day that strings several formats together. [Debriefs](info:debriefs) turns what you learn from each one into a plan.

## Who plays the interviewer

The best partner is an experienced engineer who interviews for their own company. A peer preparing for interviews is also good: swap roles, because giving feedback teaches you as much as getting it. An AI model can play the interviewer, hold the clock, push back on vague answers and suggest twists; tell it to be skeptical, to reveal information only when you ask, and never to answer for you. Use all three if you can, so you don't get used to one style.

**Record every mock,** audio at least, screen if possible. You can't judge your own pacing or rambling while you're performing.

## The design mock

1. **Pick a prompt you haven't designed before.** The designs in [systemsengineering.info](https://balaji1202.github.io/systemsengineering.info/design-conversation.html) are good material, but a mock on one you've just reread tests memory, not design. Use one you've only skimmed, or a new one: a pastebin, a ticket-booking system, a code-review assistant, an internal search over a company wiki.
2. **Time-box 45 minutes:** requirements 5, estimates 4, API and data model 6, architecture 7, deep dives 15, failures and trade-offs 5, wrap-up 3.
3. **Draw** on a whiteboard tool and talk continuously.
4. **Grade** with the rubric below, then listen to the recording.

### The rubric

Score each dimension from 1 to 5, with a sentence of evidence:

| Dimension | What a 5 looks like |
|---|---|
| Requirements | Asked five to eight sharp questions; wrote functional and non-functional lists; agreed scope |
| Estimates | Clear assumptions; numbers that drove at least two decisions |
| Structure | Announced the plan, kept to time, signposted transitions |
| API and data model | Concrete endpoints and schema; access patterns named; storage choice justified |
| Architecture | A coherent diagram, with read and write paths traced through it; no unexplained boxes |
| Depth | Went three levels into the hardest component, with numbers |
| Failure thinking | Walked through failures of each component and their effect on users |
| Trade-offs | Named alternatives and what was given up; didn't claim perfection |
| Quality and evals (AI prompts) | Said how quality would be measured, with what data and graders, and when it runs |
| Communication | Clear and calm; checked in with the interviewer; handled interruptions |
| Honesty | Said "I'm not sure; here's how I'd find out" where appropriate |

### Listening back

Listen once for **content** (what did I skip?) and once for **delivery** (filler words, rambling, long silences, did I check in?). Common patterns:

- Boxes before requirements.
- Estimates that end in a number and no decision.
- Technologies as answers ("use Kafka") without the property you needed (a durable, replayable log with several consumers).
- Staying at one level: all high-level, or all detail.
- Failures only when prompted.
- Never mentioning cost, security or operability.
- For AI prompts: no evals, or an agent where a fixed workflow would do.

Afterwards, write the clean one-page version of the design. Writing exposes the gaps you glossed over aloud, and the page goes into your prep sheets ([The system design round](info:system-design-round)).

## Going deeper

Early mocks tend to be wide and shallow: many components named, none examined. Depth is what separates a senior answer from a competent one, and failure thinking is where depth shows most. So the second kind of mock changes the emphasis: **fewer boxes, harder questions.**

Spend only twelve minutes on requirements, estimates and the high-level picture, then **twenty minutes on two deep dives** and eight on failures. For each deep dive, descend through these layers:

1. **What invariant must hold?** "A lease is never held by two workers." "No refund is issued twice." "A user never sees another tenant's document."
2. **What mechanism enforces it?** Fencing tokens, a unique constraint, an idempotency key, a permission filter applied inside retrieval.
3. **What does it cost?** A round trip, an fsync, an extra query, latency on every request.
4. **How does it fail?** A partition, a pause, a duplicate message, a stale cache.
5. **How would you test it?** A failure-injection test, an invariant checker, an eval case.
6. **How would you see it going wrong?** The metric or trace that would show it.

Then run a **failure round**. For each component, answer in one sentence: what happens, what the user sees, how it's detected, and how it recovers. Cover a node crash, a network partition, a slow dependency, a duplicate message, a deploy in progress, a full disk, a poisoned input, a thundering herd after recovery, and, for AI systems, the model provider being down or slow.

Phrases that help you stay precise:

- "The invariant I care about here is..."
- "The cost of that choice is..., which I'd accept because..."
- "The number that would change my mind is..."
- "I'm not certain; I'd test it by..."

## Twists

Real design discussions rarely go to plan. Halfway through, someone asks "what if traffic is a hundred times that?" How you adapt, calmly and with numbers, is what interviewers remember.

Run the third kind of mock in two phases: twenty-five minutes of normal design with one deep dive, then twenty minutes of **three twists** introduced one at a time by your partner, about five minutes each.

### The twist menu

- **Scale:** "Traffic grows a hundredfold in six months. What breaks first?"
- **Failure:** "A whole region is gone. What do users see? What data might be lost?"
- **Consistency:** "Two users book the last seat at the same moment from different continents."
- **Cost:** "Finance needs the bill cut by 40 percent. What do you give up, in what order?"
- **Security:** "A customer can see another customer's data. How do you investigate?"
- **Dependency:** "Your payment, email or model provider is down for six hours."
- **Migration:** "Move to a different database with no downtime."
- **Requirements:** "Now it must support offline use", "multi-tenancy", "deleting a user's data on request".

AI-specific twists:

- "The model provider deprecates the model you use in three months."
- "Evals say 92 percent, but the CEO just found a terrible answer and forwarded it to everyone."
- "One of the indexed documents contains instructions aimed at the model."
- "Usage grows tenfold, and the per-request model cost now exceeds what customers pay."

### Answering a twist

1. **Restate it** and the assumption it changes.
2. **Recompute** the one or two numbers it affects.
3. **Find what breaks first,** using your architecture and the numbers.
4. **Propose the smallest change** that restores the invariant, then the longer-term fix.
5. **State the trade-off** and how you'd verify it.

For example, for a URL shortener designed at 20,000 reads per second, "traffic grows a hundredfold" means 2 million reads per second. If the cache absorbs 95 percent, the database still sees 100,000 per second, more than one primary can serve. First change: more cache capacity and caching at the edge. Next: shard the link table by code hash. Writes grow too, but from a much lower base, and a handful of shards would cover them. To verify: an open-loop load test at ten and a hundred times current traffic.

When you quote your own measurements in an answer, quote them with their limits: "In my tests, on a laptop, opening a database connection per request instead of pooling made latency many times worse, so I'd pool." Concrete experience, stated with its context, reads as expertise.

## The mock day

A mock day strings several formats together, like a real onsite, and shows where fatigue and nerves appear. About four hours:

1. **Coding (45 minutes):** a practical problem, such as a key-value store with TTL or a bounded worker pool.
2. **Break (10 minutes).**
3. **Debugging (45 minutes):** your partner breaks something in one of your own projects (an N+1 query, a leaked thread, an exhausted pool, a missing index, a prompt that lets retrieved text override instructions) and you find it, narrating.
4. **Break (10 minutes).**
5. **SQL and data (40 minutes):** a top-n-per-group query with window functions, an index-and-plan question, a short schema design.
6. **Break (10 minutes).**
7. **Behavioral (30 minutes):** four questions from your [story bank](info:story-bank), with follow-ups.
8. **Debrief (30 minutes).**

Rubrics for the other formats, each scored 1 to 5 with evidence:

- **Coding:** clarified the problem; stated approach and complexity; correct, with tests and edge cases; readable; talked while coding; raised concurrency, memory and failure.
- **Debugging:** stated hypotheses before measuring; chose the cheapest discriminating check; reproduced before fixing; found the cause, not a symptom; proposed a guard.
- **SQL:** correct results; reasoned about plans and indexes; handled NULLs and duplicates.
- **Behavioral:** specific, honest, structured, reflective, concise.

## When nerves hit

Slow down the first minute by restating the problem. Breathe. Write a plan before you type. "Let me think for a moment" is a perfectly professional sentence; you don't need to apologize. If your mind goes blank, go back to a small concrete example and work it by hand. The interviewer wants you to succeed, and part of what they're watching is how you think under mild pressure.

## Summary

- Rehearse aloud, timed, with a partner who pushes back, and record every mock.
- Grade design mocks on a rubric (requirements, estimates, structure, data model, architecture, depth, failures, trade-offs, evals, communication, honesty) and write the clean design afterwards.
- For depth, descend from invariant to mechanism, cost, failure, test and observation, then run a failure round.
- Practice twists: restate, recompute, find what breaks first, propose the smallest fix, state the trade-off.
- A mock day of four or five formats in a row shows where fatigue and nerves appear.
