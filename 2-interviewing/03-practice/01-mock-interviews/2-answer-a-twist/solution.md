1. **Restate.** "We need to cut model spend by 40 percent in a month, keeping quality roughly the same. Which assumption does that change? That one large-model call per question is affordable."

2. **Recompute.** "Per day: 60,000 × 3,000 = 180 million input tokens and 60,000 × 300 = 18 million output tokens. Input tokens dominate by count. Output tokens usually cost several times more each, so the two are closer in spend than in count, but input is still the bigger lever. Within the input, the system prompt and instructions are identical on every request; if they're about 1,000 of the 3,000 tokens, that's a third of input tokens repeated every time."

3. **What to change, cheapest and safest first:**
   - **Prompt caching** for the fixed prefix (system prompt and instructions). This saves money on every request with no change to the output ([Prompt caching](https://balaji1202.github.io/aiengineering.info/prompt-caching.html)).
   - **Tighter retrieval:** send 5 chunks instead of 8 if the evals show no quality loss, cutting input tokens further.
   - **Route by difficulty:** a smaller, cheaper model for simple questions (order status, opening hours), the large one for the rest. A classifier or a rule decides ([Choosing a model](https://balaji1202.github.io/aiengineering.info/choosing-a-model.html)).
   - **Answer repeated questions from a cache** of approved answers for the most frequent questions.

4. **Smallest change first:** caching and tighter retrieval this week, because they barely risk quality; routing next, because it needs evaluation.

5. **Trade-off and verification:** "Routing risks worse answers on questions misclassified as simple. I'd run the full eval set on each change, compare per category, and roll out routing to 10 percent of traffic while watching thumbs-down and handoff rates. And I'd track cost per question daily so we know when we've hit 40 percent."

Don't claim exact savings percentages for caching or routing in the interview: they depend on the provider's pricing and your traffic. Say how you'd measure them.
