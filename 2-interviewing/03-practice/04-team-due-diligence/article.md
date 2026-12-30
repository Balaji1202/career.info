# Team due diligence

Before you add a library to a project, you read its open issues, its release history and who maintains it. Before you join a team, do the same. Interviews go both ways: the quality of your questions signals seniority, and the answers protect you from a bad match.

For a career change, a bad match is especially costly. The wrong team can leave you doing your old work under a new title, or "AI engineering" that turns out to be one prompt and no production users. A year in that role sets your move back rather than forward.

## What you want to learn

- **Scope:** Will you own features or services end to end, or only glue? Is the AI work in production, with real users?
- **Technical environment:** languages, data stores, deployment, observability, test culture, how models and prompts are versioned.
- **Engineering practices:** design reviews, postmortems, how decisions are made, how model and prompt changes are evaluated before shipping.
- **People:** who you'd work with, your manager's style, how long people stay.
- **Growth:** will they support your growth into the work you want, and how is performance judged?
- **Business health:** runway, priorities, how this team connects to revenue or to the core platform.

## Questions that work

General questions that get revealing answers:

- "What did the team ship last quarter, and what went wrong along the way?"
- "Walk me through the last incident. How was it detected, and what changed afterwards?"
- "How are design decisions made and reviewed here?"
- "What does on-call look like: how often, how noisy, and what support is there?"
- "What would a successful first six months look like, concretely?"
- "What's the hardest technical problem the team is facing?"
- "Why is this role open?"
- "How have you supported engineers moving into this area from another specialty?"

Questions specific to AI teams:

- "How do you decide a prompt or model change is safe to ship? Is there an eval suite, and who maintains it?"
- "How many users does the AI feature have, and how do you hear about bad answers?"
- "What happens when the model provider has an outage, or deprecates a model you use?"
- "How do you track cost per feature or per customer? Has cost ever changed a product decision?"
- "How much of the work is building on the model, and how much is the surrounding product: UI, data, integrations?"
- "What's something the team believed about the AI feature that turned out to be wrong?"

Tailor two or three questions for each company from your research and your [tracker](info:pipeline) notes. A question that shows you read their engineering post lands far better than a generic one.

```smart header="Ask different interviewers the same question"
Ask the hiring manager and an engineer the same question, such as "what does on-call look like?" or "how do you evaluate prompt changes?". If the answers match, they're probably true. If the manager says "rarely paged" and the engineer laughs, you've learned something no single answer would tell you.
```

## Signals to read

**Green flags:**

- Specific, candid answers, including what went wrong.
- Recent postmortems, and changes that came out of them.
- Real testing and review culture; for AI teams, evals that run on changes.
- Clear ownership: people can say who owns what.
- AI features with real users, and a story about how feedback reaches the team.
- Engineers who seem to enjoy explaining their work.

**Red flags:**

- Vague answers about on-call or incidents.
- "We move fast" with no practices behind it.
- High turnover that nobody explains.
- A hiring manager who can't say what success looks like in the role.
- Surprise at questions about reliability or evaluation.
- "AI strategy" with no product in production and no users, unless you're knowingly joining an early-stage effort.
- Quality judged only by demos and gut feeling.

One signal isn't a verdict. An interviewer may be new, nervous or simply not the right person to ask. Look for **consistency across interviewers** and across sources.

## Research on your own

Read the team's engineering blog, open-source repositories, conference talks and public incident reports. If you can, have a candid fifteen-minute conversation with a current or former engineer ([Networking and referrals](info:networking-referrals)). Review sites are one-sided in both directions; treat them as hints to investigate, not as facts.

## Deal-breakers and strong positives

Before your first final round, write down your **deal-breakers** (for example: no ownership of anything that runs in production; an on-call load you can't sustain; a manager who doesn't support the move) and your **strong positives** (evals in CI; an AI feature with real users; a manager with a record of growing people). After each interview, score the team against both lists in your tracker. When offers arrive, [Deciding](info:deciding) uses these scores, and you'll be glad you wrote them before you were flattered by an offer.

## What goes wrong

- **Asking only about perks.**
- **Accepting evasive answers** about on-call, reorganizations or the product's real usage.
- **Ignoring red flags** because the offer feels flattering.
- **No questions at all,** which interviewers read as low interest.

## Summary

- Interviews go both ways; your questions show seniority and protect you from a bad match, which is especially costly in a career change.
- Learn about scope, environment, practices, people, growth and business health.
- For AI teams, ask how changes are evaluated, how many users there are, how outages and model deprecations are handled, and how cost is tracked.
- Ask several interviewers the same question and look for consistency.
- Write deal-breakers and strong positives before final rounds, and score each team against them.
