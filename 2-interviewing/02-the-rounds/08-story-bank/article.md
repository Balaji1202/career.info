# The story bank

In a design review you tell a story with evidence: the situation, the decision, the result. Behavioral interviews ask for the same thing about **you**: "Tell me about a time you disagreed with a teammate", "a project that failed", "a time you had to decide without enough information". Interviewers use your stories to predict how you'll work on their team.

You can't improvise good stories under pressure. You prepare them the way you'd prepare code: a small library of well-tested pieces that you can combine to answer many different questions. This article builds that library. [Behavioral rounds](info:behavioral-rounds) covers telling the stories well when the interviewer pushes back.

## What interviewers look for

Companies often give behavioral rounds a lot of weight for senior roles, because technical skill is necessary but not enough. The competencies they look for are similar almost everywhere:

- **Ownership and initiative:** you saw a problem and drove it without being asked.
- **Technical judgment:** you made trade-offs and can defend them.
- **Collaboration and conflict:** you disagreed constructively and reached a decision.
- **Communication and influence:** you changed minds with evidence.
- **Handling failure:** you owned a mistake and learned from it.
- **Dealing with ambiguity:** you clarified a vague problem and decided under uncertainty.
- **Mentoring and leverage:** you made others better.
- **Customer focus and impact:** you tied work to outcomes for users.
- **Learning:** you grew quickly into a new area. What you learned through the sibling projects is a natural story for this one.

Many companies publish their values or leadership principles. Read them for every Tier A company; they tell you which competencies that company's interviewers are trained to probe.

## The story shape: SOAR

Use a fixed structure so you never ramble:

- **Situation:** the context and what was at stake, in one or two sentences.
- **Obstacle:** what made it hard. A story with no difficulty teaches nothing.
- **Action:** what **you** did: your decisions, your reasoning, the trade-offs. Say "I" for your actions and "we" for the team's, honestly.
- **Result:** the measurable outcome, what changed, and what you learned.

You may know it as STAR (Situation, Task, Action, Result); the idea is the same. A told story should take about two minutes, and most of that time belongs to **Action**. That's the part that tells the interviewer how you work.

## Build the bank

Write eight to ten stories that together cover the competencies. Each story can answer several questions, so map them in a grid:

| Story | Ownership | Conflict | Failure | Ambiguity | Influence | Learning | Technical depth |
|---|---|---|---|---|---|---|---|
| The eval that proved my prompt change was worse | | | ✓ | | | ✓ | ✓ |
| Pushing the team to add idempotency keys before launch | ✓ | ✓ | | | ✓ | | ✓ |
| Turning "make search better" into a measurable project | ✓ | | | ✓ | | | ✓ |
| Learning distributed systems and AI engineering in a year | | | | | | ✓ | |

Make sure the bank includes at least:

- a real **failure**, with a real lesson,
- a **disagreement** resolved by evidence,
- an **ambiguous** project you gave structure to,
- **influence without authority**,
- a **speed of learning** story,
- a **mistake that hurt** someone or something, and how you repaired it,
- a technical achievement you're **proud of**.

## Where your stories come from

You have two sources: your work, and the projects in the sibling guides. The best stories, from either, are the moments when **your first idea was wrong and evidence changed your mind**. They show humility and method at once.

Here are shapes of stories the projects in these guides tend to produce. They're prompts for your memory, not stories to borrow:

- **"My intuition was wrong."** You were sure a service was slow because of one thing, profiled it first, and found another. Learning: write the hypothesis down before measuring.
- **"The test that lied."** A load test reported great latency because the tool waited for each response before sending the next; rebuilt as an open-loop test, it showed the stalls customers saw. Learning: validate your measuring instrument.
- **"The eval that changed my mind."** A prompt change looked clearly better on five examples you tried by hand; the eval set showed it was worse on a category you hadn't tried. Learning: don't judge model changes by eye.
- **"Convincing the team."** Events were silently lost between a database write and a publish; a crash-injection test that counted the losses persuaded the team to adopt an outbox where arguments hadn't. Learning: a reproduction persuades better than an argument.
- **"Scoping a vague request."** "Make the assistant better" became a labeled set, a baseline, and two experiments, with an honest report of what couldn't be concluded.
- **"A mistake in my own environment."** A long experiment filled the disk and crashed the database mid-run; you reran the affected measurements and added capacity checks to your scripts.

```warn header="Only tell stories you lived"
Write only what **you** experienced, with your own details and numbers. Interviewers follow up ("What did your colleague say then? What was the number before?") and borrowed or inflated stories collapse under the second question. If you lack a story for a competency, find a smaller real one, or go and get the experience, for example by volunteering for an incident review at work.
```

## Quality rules

- **Specific:** names (generic if confidential), timeframes, numbers, what was actually said.
- **Honest:** don't inflate, and don't take credit for the team's work.
- **A real obstacle.**
- **Reflection:** end with what you'd do differently now.
- **Variety:** not all from the same project or the same year.
- **Three lengths:** a thirty-second version, the two-minute version, and a five-minute version for deep follow-ups.
- **No confidential details:** describe the shape of a work problem, not internal numbers or names of unreleased products.

## The failure question

"Tell me about a time you failed" is in almost every loop. Choose a real failure with meaningful stakes, not a disguised strength ("I care too much about quality"). Structure it as: what happened, **your** part in it, how you found out, how you repaired it, and what you changed in your process afterwards. The last part is what makes it a strong answer: it shows the failure made you better.

## Making a story yours

When you draft a story from your notes:

1. Replace every placeholder with your real details and numbers.
2. Remove anything you couldn't defend under three follow-up questions.
3. Add one human detail: who disagreed, what was at stake, how it felt.
4. Mark the sentence where **you** made a decision. If you can't find one, the story isn't about you yet.
5. End with a lesson you still apply.

## Summary

- Behavioral interviews predict how you'll work; prepare stories like a library of tested parts.
- Use SOAR (Situation, Obstacle, Action, Result), about two minutes, mostly Action.
- Write eight to ten stories, map them to competencies in a grid, and cover failure, conflict, ambiguity, influence, learning, a mistake and a proud achievement.
- The best stories are where evidence changed your mind; draw them from work and from the projects in the sibling guides.
- Tell only stories you lived, with specific, honest, non-confidential details, in three lengths.
