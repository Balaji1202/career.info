> I wrote a Raft key-value store in Java and a fault injector to test it: random crashes and network partitions while clients write. To check the tests themselves, I planted two bugs I knew Raft's rules forbid. One was found in seconds. The other survived [nine] runs before the checker caught a lost write. This post shows why, and what it says about how much testing a distributed system really needs.

What changed:

- **Cut the warm-up.** "Distributed systems are fascinating" and "in today's world" tell the reader nothing they didn't know. The real story started in the fourth sentence.
- **Concrete scenario first.** What you built and what you did to it.
- **The surprise, early.** Two planted bugs with very different results is the hook. The original buried it under "some of my learnings".
- **A specific promise.** "Why, and what it says about how much testing is needed" instead of "share some learnings".

This edit is almost always the same: delete the first paragraph, and find the sentence in the second that should have been the first.
