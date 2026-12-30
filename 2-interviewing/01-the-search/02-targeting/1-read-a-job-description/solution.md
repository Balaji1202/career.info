**Must-haves:**

- 5+ years building production software (any stack counts).
- Shipping LLM features to real users.
- Strong TypeScript or Java.
- SQL and Postgres.
- Evals for LLM systems.

**Nice-to-haves:**

- Python.
- LangGraph or a similar framework (a tool; the concepts are covered in [the agent loop](https://balaji1202.github.io/aiengineering.info/agent-loop.html) and [checkpoints](https://balaji1202.github.io/aiengineering.info/checkpoints.html)).
- Kubernetes.
- Fine-tuning and open-source contributions (listed as "bonus").

**Signals about the work:**

- A production assistant with real traffic: there are users, so quality and incidents matter.
- "Catch regressions before release": they value evals in CI.
- "Take actions such as refunds safely": agent safety, idempotency and approvals are in scope.
- On-call one week in six: a real operational load. Ask how noisy it is.

**Red flags:** none obvious. "Tens of thousands of shoppers" is specific, the work is described concretely, and the requirements are realistic.

**Apply?** Yes. The reader can evidence Java (from java.info), SQL and Postgres, and evals (the returns agent eval suite) with links. Production software years count. That's most of the must-haves.

**Gaps to prepare:**

1. *"Shipping LLM features to real users."* If they haven't done this at work, the honest answer separates what they built (the returns agent, with checkpoints, approvals and evals in CI) from what they haven't had (real user traffic), and names what they'd watch first in production: quality regressions, cost per conversation, latency, and escalation rate.
2. *On-call for backend services.* Any on-call they've done counts as incident experience, whatever the system; add the systems-side drills they've run (load tests, failure injection), clearly labeled as exercises.
