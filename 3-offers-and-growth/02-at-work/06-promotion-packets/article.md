# Promotion packets

An engineer spends a year leading work across three teams, and the promotion doesn't come. The reason isn't the work. In many companies, a group of managers and senior engineers decides promotions together, in a meeting often called calibration, and most of them have never seen your work.

So your case has to be **legible to people who weren't there**. The strongest case is written down, backed by evidence they can check, and argued for in the room by a sponsor. This article covers writing it. The format varies by company, so adapt the structure to yours; the principles carry over.

## What the decision-makers need

- **A written case.** The scope you work at, the evidence of your impact, and how it goes beyond the expectations of your current level.
- **A sponsor.** Usually your manager, sometimes also a senior engineer, who'll argue for you in calibration and answer questions about your work.
- **Evidence they can verify.** Design documents, launch results, metrics, and feedback from peers.
- **Timing.** Promotions usually follow a review cycle and a budget. Ask your manager when decisions are made, and what needs to be ready by when.

Most companies publish expectations for each level, sometimes called a career ladder or leveling guide. Get yours and read the next level's description carefully. Your packet should answer it, point by point, in its own vocabulary.

## The packet

Adapt this to your company's format:

1. **Summary.** The target level and role, in two sentences.
2. **Scope.** The systems and teams you own or influence now.
3. **Impact.** Three to five outcomes, each with a metric and what it enabled.
4. **Technical leadership.** Designs you wrote, reviews you did, people you mentored, standards you raised.
5. **Peer evidence.** Colleagues who can confirm specifics.
6. **Growth areas.** Where you're still growing, stated honestly, with a plan.

## Impact, not activity

The most common weakness of a packet is that it lists what you did instead of what changed because you did it. Compare:

- **Activity:** "Worked on the orders service. Wrote a proposal for an index. Participated in on-call. Mentored a junior engineer."
- **Impact:** "Cut the account page's API latency (p95 [1.4 s → 260 ms]) by tracing an N+1 pattern from the client's requests and shipping the fix behind a flag; account-page support tickets about slowness fell from [N] to [M] a month. The comparison-test approach I introduced is now the team's standard for query changes."

The second has a result, a measure, and a lasting effect beyond the change itself. Each impact entry should answer: what was the problem, what did you do, what changed (with a number), and what did it make possible?

```smart header="Your evidence file is your packet's first draft"
If you've kept your [evidence file](info:evidence-file) current, most of the packet is already written: the impact entries are your strongest claims, and the "seen by" fields are your peer evidence. If you haven't, start now; the next cycle comes faster than you think.
```

## Peer evidence

Calibration committees trust what other people say about you more than what you say about yourself. For each impact entry, name one or two colleagues who can confirm it, and ask them first:

> I'm putting together my promotion packet for this cycle. Would you be comfortable being listed as someone who can speak to the orders latency work? If anyone asks, the main points would be the analysis, the rollout, and the comparison tests.

Telling them what you'd like them to confirm makes it easy for them, and ensures they remember the details.

## Growth areas, honestly

Every packet has gaps, and the committee will see them whether you name them or not. Naming them yourself, with a plan, shows judgment:

> **Growth areas.** I haven't yet led a project across more than two teams. Next half, I'll lead the checkout error-code rollout, which involves the web, mobile, and payments teams. I'm still building depth in Kafka; I'm working on the order-events consumer with Priya reviewing.

A gap with a plan reads as self-awareness. A gap the committee finds on its own reads as a blind spot.

## The conversation with your manager

Your manager is usually your sponsor, so they need to be convinced first, well before the deadline. Frame it as growth and value, not entitlement:

> Over the last two quarters I've led the orders latency fix and the error-code rollout across three teams. I'd like to work toward [next level], and I want to understand what it would take. Could we go through the ladder together, and agree what I'd need to show by the next cycle?

Ask for specific criteria and dates. If the answer is vague, ask what's missing. If it's "not this cycle", ask what would make it the next one, and write that down. If it stays vague cycle after cycle, that's information too: decide, deliberately, how long you'll wait before relying on [a transfer](info:internal-transfer) or an external move.

## What goes wrong

- **Assuming good work is automatically visible.** It isn't, especially work in a team you've only recently joined.
- **Activities instead of outcomes.**
- **No sponsor**, or a sponsor who hasn't seen the packet before calibration.
- **Ignoring the ladder's language**, so the committee has to translate your work into their criteria.
- **Vague promises with no dates.** "Maybe next cycle" without criteria isn't a plan.

## Summary

- Promotions are often decided by people who haven't seen your work; your case must be written, evidenced, and sponsored.
- Read your company's leveling guide and answer the next level's expectations in its own words.
- Packet: summary, scope, impact, technical leadership, peer evidence, and growth areas.
- Write impact, not activity: problem, action, measured change, and what it enabled.
- Ask peers before naming them, and tell them what to confirm.
- Name your gaps with a plan.
- Get your manager's support early, with specific criteria and dates.
