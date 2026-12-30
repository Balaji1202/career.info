What's missing:

- **No situation**: what feature, what issues, what was at stake?
- **No obstacle**: why didn't the team already have evals? Who disagreed?
- **No "I"**: we can't tell what the candidate did. For an influence question, that's the whole point.
- **No numbers**: "improved a lot" is unverifiable.
- **A generic lesson.**

A rewrite:

> **Situation.** Our team shipped an AI summary of customer orders in the support dashboard. Agents started reporting summaries that mentioned the wrong order, but nobody could say how often.
>
> **Obstacle.** The team lead's view was that prompt tweaks were quick and evals would slow us down, and I was the newest engineer on the team, with no say over the roadmap.
>
> **Action.** Instead of arguing, **I spent two evenings labeling 150 real summaries from the logs, with support's help, and found 11 that referenced the wrong order** — all of them in conversations that involved more than one order. I showed the lead the 11 examples and proposed something small: run the 150 cases on every prompt change, in CI, which I'd set up. He agreed to try it for a month. The next prompt change, which everyone had liked in manual testing, failed 6 cases the old prompt passed, and we didn't ship it.
>
> **Result.** Over the next quarter, wrong-order summaries in our sample went from 11 in 150 to 2, and the eval run became a required check. What I learned: a small labeled set and a concrete failure persuaded where an argument about best practice hadn't. Now I start any quality discussion by labeling real examples first.

The decision sentence is in bold. Note the numbers are invented for this exercise; in your own story, use only real ones.
