# Technical writing

Most engineering writing is already around you: commit messages, pull request descriptions, design documents, a post about a tricky bug that helped people the author never met. Writing is how an idea reaches people who weren't in the room.

A published technical article is the most scalable proof of how you think. It shows structure, honesty about uncertainty, and the ability to explain, which are three things interviews try to measure in an hour. And it works without you: people read it without scheduling anything.

This article is about writing one: what to write about, how to structure it, and how to get it out the door.

## What makes an article worth reading

- **A real problem and a real result.** Not a rehash of documentation, but something you did: "I tried to break my own Raft implementation; here's what random testing found and what it didn't."
- **Evidence.** Numbers with their setup, code a reader can run, a repository to clone.
- **Honesty.** What surprised you, what failed, what you couldn't conclude, and the limits of your measurements.
- **One thread.** One question answered, not five topics touched.
- **Respect for the reader's time.** A strong opening, short sections, and a diagram where it helps.

## Topics from your own work

You have more to write about than you think. Each project in the sibling tutorials has at least one result that surprised someone. A few that work well:

1. **"What my chaos test missed."** Your [Raft store](https://balaji1202.github.io/systemsengineering.info/raft-kv-store.html), the bugs [fault injection](https://balaji1202.github.io/systemsengineering.info/fault-injection.html) found quickly, and the subtle ones it found slowly or not at all. What that says about testing distributed systems.
2. **"The load test that lied."** Closed-loop versus open-loop load generation, and how coordinated omission hid your real tail latency. See [load testing](https://balaji1202.github.io/systemsengineering.info/load-testing.html).
3. **"Profiling beat my intuition."** A [performance investigation](https://balaji1202.github.io/systemsengineering.info/performance-investigation.html) where the cause you suspected wasn't the real one.
4. **"How a frozen worker can corrupt your jobs."** Leases, the process pause that breaks them, and fencing tokens, from the [scheduler](https://balaji1202.github.io/systemsengineering.info/workers-leases.html).
5. **"Silent event loss and the outbox."** A demonstration of the dual-write problem, and the [outbox](https://balaji1202.github.io/systemsengineering.info/outbox.html) fix under crash injection.
6. **"What 24 test cases told me about my LLM pipeline."** The [triage eval](https://balaji1202.github.io/aiengineering.info/triage-eval.html): spec gaps versus model errors, and why the labeling guide mattered more than the prompt.
7. **"Putting the rules in the tool, not the prompt."** How the [returns agent](https://balaji1202.github.io/aiengineering.info/agent-plan.html) keeps refund limits and ownership checks in code, and what the injection tests showed.
8. **"What transferred and what didn't."** A reflective piece on your own move, say from mobile to platform work or from QA to SRE. Useful to the many people making a similar one.

Pick the one where you have the best evidence and the clearest surprise. A surprise is what makes an article worth reading: if everything went as expected, there's no story.

## A structure that works

1. **A title that promises a specific insight.** "How a frozen worker can corrupt your jobs" beats "Notes on distributed job scheduling".
2. **The opening**, three to five sentences: the problem, why it matters, and what the reader will learn.
3. **The setup.** Just enough context to follow, and a link to the repository.
4. **The investigation**, told in order, with the key code and the numbers.
5. **What went wrong or surprised you.**
6. **Takeaways.** Three to five lessons a reader can use on their own systems.
7. **Limitations.** What you didn't test, and caveats about the measurements.
8. **Reproduce it.** The commands and the repository link.

A thousand to two thousand words is plenty. A good diagram is worth a section.

Here's an opening for topic 4:

> A worker claims a job, takes a lease for 30 seconds, and starts working. Then the JVM pauses for 40 seconds: a long garbage collection, or a laptop lid closing. The lease expires, another worker takes the job and finishes it. Then the first worker wakes up, unaware that anything happened, and writes its result over the second one's. In this post I'll show this happening in a real scheduler, and the one-line change, a fencing token, that makes it impossible.

It states the problem concretely, in the first paragraph, and promises a specific result.

## The writing process

1. **Write the thesis first**: one paragraph saying what the article shows. If you can't write it, you're not ready to write the article.
2. **Outline in bullets**, following the structure above.
3. **Write a bad first draft quickly.** Don't edit while drafting.
4. **Edit in a separate session.** Cut the first paragraph (it's usually a warm-up), then cut every sentence that doesn't move the argument.
5. **Read it aloud.** Fix every place you stumble.
6. **Verify every number** against your scripts. Rerun anything you're not sure of.
7. **Ask a colleague to read for confusion**, not praise: "Where did you get lost?"
8. **Check confidentiality and licensing.** No employer data, no code you don't have the right to publish.

```smart header="AI as a reviewer, not a writer"
An AI model makes a good skeptical reader. Ask it to find unclear steps, claims without evidence, and missing caveats in your draft, and to list them rather than rewrite anything. Then decide for yourself what to change, and write the prose yourself. An article is evidence of how *you* think; if a model wrote it, it's evidence of nothing, and readers increasingly notice.
```

## Where to publish

Publish on your own site, or on a blog platform with your own domain if possible, so you own the content and the links don't break. If you cross-post to other platforms, set the canonical link to your original.

Then share it, briefly and with substance, where people who'd care will see it: your professional network, a community for the topic, an engineering newsletter if it's strong. Don't chase reach. One article read carefully by ten engineers who hire for the roles you want is worth more than thousands of skims. [Online presence](info:online-presence) covers sharing in more detail.

When someone finds a mistake, thank them, check it, and correct it visibly with an "Update" note. A public correction builds more trust than the mistake cost.

## What goes wrong

- **Overclaiming from a small measurement.** State the sample size and the setup, and don't generalize from one laptop to "PostgreSQL is slow at X".
- **Writing about what you read, not what you did.**
- **A title that promises more than the article delivers.**
- **Burying the result** in the sixth section.
- **Publishing code or data you don't have the right to.**
- **Waiting for perfect.** A clear, honest article now beats a brilliant one that's never published. Set a date and ship it.

## Summary

- An article is the most scalable proof of how you think: structure, honesty, and explanation.
- Write about something you did, with evidence, a surprise, and one thread.
- Structure: a specific title, a concrete opening, setup, the investigation, the surprise, takeaways, limitations, and how to reproduce.
- Thesis first, fast draft, separate edit, read aloud, verify numbers, get a reader.
- Use AI to find gaps, not to write the prose.
- Publish where you own it, share with substance, correct mistakes publicly, and don't wait for perfect.
