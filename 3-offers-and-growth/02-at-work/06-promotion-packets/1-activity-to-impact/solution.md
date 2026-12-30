1. "Checkout failures all returned a bare `400`, so users saw 'Something went wrong' whether their card had expired or an item had sold out. I designed specific error codes with the web and mobile teams and shipped them behind a flag. Generic checkout errors fell by [85] percent and 'checkout error' support tickets by [40] percent; both apps now show actionable messages."

2. "The orders service had two runbooks, both out of date. I joined on-call, rewrote the runbooks for the four alerts that fired most, and added a dashboard linking each alert to its runbook. In the next quarter, median time to mitigate for those alerts went from [35] to [15] minutes, and two engineers new to the rotation handled incidents without escalating."

3. "Support agents spent [4] minutes per ticket on routing and lookup. I built a triage step that classifies each email, finds the order, and drafts a reply for an agent to check, never sending anything itself, with an eval set of [50] anonymized tickets reviewed with the support lead. In a two-week pilot with [six] agents, handling time per ticket fell by [30] percent; the support lead asked to roll it out to the whole team."

4. "Platform reviews were bottlenecked on two senior engineers, with pull requests waiting [2] days for review. I took on a regular share of reviews in the services I know, and wrote a review checklist for query changes (plans, indexes, comparison tests) that the team adopted. Median time to first review fell to [6] hours."

The pattern: lead with the problem, so the reader knows why it mattered; then your action; then a number; then the lasting effect, which is often the strongest evidence of the next level ("the team adopted", "asked to roll it out").
