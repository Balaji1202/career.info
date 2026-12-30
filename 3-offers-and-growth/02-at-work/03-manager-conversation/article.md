# The conversation with your manager

Two engineers ask their manager for the same thing. The first says, "I'd like to do more platform work at some point." The second says, "I'd like a day a week on the orders service for two sprints, starting with a slow endpoint I've measured, with Sam reviewing." The first gets sympathy. The second gets an answer.

Asking to move toward different work, whether that's backend, platform, reliability, or AI systems, is a request like any other: it succeeds when it connects to what the listener cares about and comes with evidence. Managers want engineers who grow, and many teams are short of people who can work across boundaries. This article prepares you so the conversation is confident and concrete instead of vague. Its examples follow Asha, the frontend engineer from [Find a problem](info:find-a-problem), asking for time on the orders service.

## Say what you want, precisely

"I'd like to do more platform work" is too vague to act on. Your manager can't say yes to it; they can only sympathize. Decide what you're actually asking for, in one sentence:

- "I'd like to spend about a quarter of my sprint capacity on the orders service and the BFF, with a backend engineer reviewing my work."
- "I'd like to own the work to speed up the account page, from the API query to the cache."
- "I'd like to join the on-call shadow rotation and take over a small service."
- "I'd like to build the first version of the ticket classifier, with the data team reviewing the evaluation."

A specific request lets your manager say yes, say no, or negotiate. All three are progress.

## Build an evidence page

Prepare one page you can show or leave behind. It has four parts:

1. **What I've built and measured.** Three or four lines from your [evidence file](info:evidence-file), with numbers: the scheduler's crash tests and load test, the ledger, and above all the work you've done in the new area at your job, such as [the orders fix](info:proposals).
2. **What I can do now**, in plain language: "I can read an `EXPLAIN` plan and fix a slow query. I can design for retries and idempotency. I can deploy and observe a service."
3. **The problem I found here**, with its numbers: "The account page waits 1.4 s on one endpoint, for about 60,000 views a week." And your proposal for it.
4. **What I'm asking for**: the one sentence, and how you'll keep your current commitments covered.

Notice that part 3 is about your manager's product, not your side projects. Side projects show capability; a problem in the team's own system shows you can apply it where it matters to them.

## Anticipate the reactions

Think through the likely responses before the meeting.

| They say | What it may mean | Your response |
|---|---|---|
| "We need you on your current work right now." | A capacity concern | Offer a small, bounded start: one ticket, a few hours a week, and show how you'll protect your current delivery. |
| "Are you sure you want to leave what you do now?" | They're worried about losing you | You want to broaden, not abandon: someone who works across both areas is valuable to the team. |
| "That's not in your role or level." | A process constraint | Ask what the path is, and what evidence they'd need to see. |
| "Let's revisit after the release." | A soft delay | Agree on a date, and write it down. |
| "Which team would you work with?" | A test of how serious you are | Name two teams and the specific problems you'd help with. |

You're not trying to win. You want a concrete next step, a date to review it, and ideally a sponsor: someone who'll speak for you when you're not in the room.

## Questions to ask

Bring a few questions, and pick the two you most want answered:

- "What would you need to see from me to support moving more of my work toward [the area]?"
- "Which problems in [the area] does the team have that I could help with?"
- "Who'd be a good person to review my work in [the area] and mentor me?"
- "How have other people here made this kind of move? What worked?"
- "When should we check in on this again?"

## Hold the meeting

- **Book it properly**: a 30-minute one-on-one, with the topic stated in the invitation: "I'd like to talk about my growth and moving toward platform work." Don't spring it on them at the end of a status meeting.
- **Lead with value.** Start with what you want to do for the team, then what it means for you.
- **Bring the page**, but let the conversation flow.
- **Listen for constraints**, and ask follow-up questions instead of defending.
- **Agree on one concrete next step**, with a date.
- **Follow up in writing the same day.**

The follow-up is a short message that turns a conversation into an agreement:

```text
Thanks for the time today. To make sure I've got it right:

- I'll take the orders endpoint fix this sprint, with Sam reviewing.
- That's about a day a week; I'll keep the checkout redesign on track.
- We'll check in on [date] about whether to make orders work a regular
  part of my sprints, and whether I can join the on-call shadow rotation.

Let me know if I missed anything.
```

```smart header="Why the written follow-up matters"
Two people leave the same meeting remembering different agreements. A three-line summary, sent the same day, fixes that, costs nothing, and gives your manager something to forward when they need to argue for you with their own manager.
```

## If the answer is "not now" or "no"

It happens, and it's information, not a verdict. Ask what would change the answer and when to ask again. Keep delivering in your current role and keep building evidence.

A "no" with clear reasons is useful: it tells you what to work on. A vague "no", repeated, tells you to look elsewhere: another team in the company ([internal transfer](info:internal-transfer)) or another company. Decide how long you're willing to wait before you take that path.

## What goes wrong

- **Enthusiasm without evidence or a request.**
- **Ultimatums or threats to leave.** They usually damage trust, and if you're not ready to act on them, they damage your credibility too.
- **Criticizing your current team** or the team that owns the area you want to join.
- **Asking for too much at once**: a new title, a new team, and a promotion in one meeting.
- **No follow-up**, so nothing happens.

## Summary

- Replace "more platform work" with a specific request: a share of time, a named service or problem, a reviewer.
- Bring one page: what you've built and measured, what you can do, a problem in the team's own system, and your request.
- Prepare for the common reactions; aim for a next step, a date, and a sponsor.
- Book a proper one-on-one, lead with value for the team, listen, and follow up in writing the same day.
- Treat "not now" as information: ask what would change it, and decide how long you'll wait.
