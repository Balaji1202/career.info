importance: 5

---

# Answer the objections

In the review of the orders proposal, Sam (the owner) and Priya (a staff engineer) raise these points. For each, write your answer, and say whether and how you'd change the proposal.

1. Sam: "We tried adding an index to `orders` last year and it caused a write slowdown during the sale. We rolled it back."
2. Priya: "Comparing old and new results for 1,000 sampled users doesn't prove much. What about users with thousands of orders?"
3. Sam: "Honestly, I'd rather just cache it in Redis for five minutes."
4. Priya: "Who's on call for this if it breaks at night?"
