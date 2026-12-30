Asha's proposal:

> **Proposal for Q2**
>
> I'd like to spend about half my time (Monday to Wednesday mornings) on backend and infrastructure work, on two projects:
>
> 1. **Checkout errors (orders and checkout services).** Replace the generic `400` from `/cart/checkout` with specific error codes, so the page can tell people what went wrong. *Goal:* checkout failures shown as "Something went wrong" reduced by [80] percent; support tickets tagged "checkout error" down, measured over four weeks after release.
> 2. **Support inbox triage (new, small).** A backend step that classifies incoming support emails and drafts a reply for an agent to check, never sending anything itself. Built with the support lead, using the approach from aiengineering.info's [triage pipeline](https://balaji1202.github.io/aiengineering.info/triage-plan.html). *Goal:* an eval set of [50] real, anonymized tickets with category accuracy measured and reviewed by the support lead; a pilot with two agents for two weeks.
>
> **Reviewer:** Sam (orders service owner) for project 1; Priya (staff engineer) for the design of project 2.
>
> **Frontend:** I keep ownership of the account and checkout pages. The product page work moves to Lee, who's agreed; I'll pair with Lee for the first week. Frontend reviews continue Thursdays and Fridays.
>
> **Review:** [date], at the end of the quarter, with results for both goals and the backend team's feedback.

Why this works:

- Project 1 builds on the first win and uses Asha's frontend knowledge directly: she knows exactly which error messages users need.
- Project 2 stretches her into AI systems work with a safe design (drafts, never sends) and a measurable goal that a non-engineer, the support lead, can judge.
- The frontend plan names a person who has agreed, so her manager doesn't have to solve it.
