**Days 1 to 30: learn**

- Ship one small change to production by day 10. *Done when it's deployed and I've watched it in the dashboards.*
- Read the last six months of postmortems and the runbooks for all three systems; write one page of questions. *Done when every question is answered or assigned.*
- Shadow two on-call shifts. *Done when I've followed at least one real alert from page to resolution.*
- One-on-ones with every teammate and the two teams that depend on us most. *Done when I've asked each "what do you wish new people knew?"*
- Agree 30/60/90 expectations with my manager in writing. *Done in week one.* **(ask)**

**Days 30 to 60: contribute**

- A bounded project with a design doc first: for example, idempotency keys on the payments webhook handler, if duplicates are a known problem. **(ask)** *Done when it's shipped behind a flag and the duplicate rate is measured before and after.*
- Fix one pain point I noticed while shadowing: a stale runbook step or a missing dashboard panel. *Done when the next on-call engineer uses it.*
- Ask for feedback at day 30 and pick one thing to act on visibly.

**Days 60 to 90: own**

- Own one of the three systems, probably the webhooks, **(ask)** end to end: alerts, dashboard, runbook.
- Take two on-call shifts with a backup.
- A 15-minute internal talk: "What the webhooks do, how they fail, and how to debug them", written for the next new joiner.
- Propose a next-quarter plan for the system I own.

Items marked **(ask)** are the ones to check with my manager in week one. Which project and which system depend on the team's priorities, which I can't know yet. The structure of the plan is mine; the specifics should be theirs.

Notice what's missing: nothing about the LLM gateway beyond reading. With three systems, trying to learn all of them deeply in 90 days means owning none. Ask your manager which one matters most, and go deep there.
