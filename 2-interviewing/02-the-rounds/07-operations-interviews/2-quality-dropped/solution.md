1. **Confirm and scope it.** Is the rise real or caused by a UI change to the feedback button? Which topics, customers or languages? Is it gradual or did it start on a specific day?
2. **Ask what changed in that window**, including the AI-specific changes: prompt versions, model version (including a provider-side model update if you pin an alias rather than a version), retrieval index rebuilds, new or edited documents, chunking changes, a new product launch that brings new kinds of questions.
3. **Read the bad conversations.** Pull traces for a sample of thumbs-down answers and look at what was retrieved and what the model said. Classify the failures: wrong document retrieved, right document but wrong answer, outdated information, refused when it should have answered, and so on.
4. **Check the evals.** Do they still pass? If yes, the eval set doesn't cover what's failing, which is a finding in itself.
5. **Mitigate** if a change is clearly responsible: roll back the prompt or pin the previous model version.
6. **Fix and guard.** Add the failing conversations (scrubbed of personal data) to the eval set, so this regression would fail CI next time ([Regression testing](https://balaji1202.github.io/aiengineering.info/regression-testing.html)). Consider an alert on thumbs-down rate or on grader scores over sampled production traffic.

The key insight to say out loud: "Healthy dashboards don't mean correct answers. For AI features, quality needs its own signals, and the eval set has to keep growing from real failures."
