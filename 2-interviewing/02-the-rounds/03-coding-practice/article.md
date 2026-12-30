# Coding practice

Writing working code at your desk, with time to look things up, is one skill. Interview coding is a narrower skill: **writing clean, correct code while talking, under a time limit, in front of someone, on problems of a particular style.** Fluency under observation comes from deliberate practice, and a short, structured plan beats months of random puzzles.

This article is the plan: which problems to practice, how to run a session, and how to track progress. [The technical screen](info:technical-screen) covers how to perform on the day.

## Pick your interview language

Use the language you're fastest and most correct in, as long as the company allows it (ask the recruiter). For readers of these guides that's often Java, since the sibling projects use it, but Python, TypeScript, Go, or another language is fine if it's the one you're fastest in:

- **Java** has the richer standard library for these problems (`PriorityQueue`, `TreeMap`, `ArrayDeque`, `LinkedHashMap`, `ConcurrentHashMap`, executors) and is the language most backend interviewers expect.
- **TypeScript** and JavaScript have no heap or sorted map in the standard library, so you'd write those yourself under time pressure.

Pick one and practice only in it. Switching languages between sessions slows you down for both.

## What to practice

Favor practical, systems-flavored problems over obscure puzzles. Many interviews for these roles use them, and the practice also transfers to real work.

### The core patterns

Ten families cover most algorithm questions:

1. **Hash maps and sets:** counting, deduplication, two-sum variants.
2. **Sorting, intervals and sweep lines:** merge intervals, meeting rooms, top-k.
3. **Heaps:** scheduling, k-way merge, streaming top-k.
4. **Stacks and queues:** parsing, bracket matching, monotonic stacks.
5. **Linked lists and caches:** LRU (a hash map plus a doubly linked list).
6. **Trees and tries:** prefix search, hierarchies.
7. **Graphs:** BFS, DFS, topological sort (for dependency ordering), shortest paths.
8. **Binary search:** on sorted data and on the answer.
9. **Dynamic programming,** at an introductory level.
10. **Strings and parsing:** log lines, tokenizing, small state machines.

If complexity analysis feels rusty, reread [Complexity](https://balaji1202.github.io/java.info/complexity.html). [Collections internals](https://balaji1202.github.io/java.info/collections-internals.html) explains why `HashMap` lookups are O(1) on average and when they aren't, which interviewers love to ask. [Searching and sorting](https://balaji1202.github.io/java.info/searching-sorting.html) covers binary search and the sorting guarantees you'll lean on.

### Practical systems problems

These are the problems that make a backend or AI-platform interview feel different from a puzzle contest:

- An **LRU cache** with O(1) operations, then a thread-safe version.
- A **rate limiter**: token bucket and sliding window.
- A **bounded worker pool** with graceful shutdown and error propagation.
- An **in-memory key-value store with TTL**.
- **Log aggregation:** parse lines, find top endpoints and latency percentiles.
- A **job scheduler** with priorities and retries.
- A **consistent-hashing ring** with virtual nodes.
- **Cursor pagination** and an **idempotency-key store**.

### AI-flavored problems

Applied AI roles add problems from their own daily work. None needs a real model; they're about the code around it:

- **Retry with backoff and jitter** for a model API that returns rate-limit and overload errors, honoring a `Retry-After` header ([API errors](https://balaji1202.github.io/aiengineering.info/api-errors.html)).
- A **token-bucket limiter** that budgets tokens per minute rather than requests.
- **Top-k by cosine similarity** over a list of vectors, with a heap.
- A **chunker** that splits text into windows of N tokens with M tokens of overlap.
- A **streaming parser** that turns server-sent event lines into complete messages.
- A **tool-call dispatcher**: given a tool name and JSON arguments, validate and route them, rejecting unknown tools.
- An **eval scorer**: given predictions and labels, compute accuracy and per-category breakdowns.

### SQL

Joins (inner, left, anti-joins), aggregates with `HAVING`, window functions (`ROW_NUMBER`, `RANK`, `LAG`, running totals), CTEs, top-n per group, and reading `EXPLAIN` output. Practice against a real Postgres, not on paper.

## Java idioms worth having in your fingers

Fluency means not stopping to look these up:

| Need | Java |
|---|---|
| Count occurrences | `counts.merge(word, 1, Integer::sum)` |
| Group into lists | `map.computeIfAbsent(key, k -> new ArrayList<>()).add(value)` |
| Min-heap / max-heap | `new PriorityQueue<>(Comparator.comparingInt(Task::priority))`, `.reversed()` |
| Stack and queue | `ArrayDeque` with `push`/`pop` and `offer`/`poll` |
| Floor and ceiling lookups | `TreeMap.floorKey`, `ceilingEntry` |
| Small value types | `record Hit(String id, double score) {}` |
| Thread-safe map | `ConcurrentHashMap` with `compute` |
| A pool of workers | `Executors.newFixedThreadPool(n)` or `newVirtualThreadPerTaskExecutor()` |

The concurrency problems lean on [concurrent collections](https://balaji1202.github.io/java.info/concurrent-collections.html) and [executors](https://balaji1202.github.io/java.info/executors.html).

## The plan: four weeks, twenty sessions

- **Five sessions a week, 45 to 60 minutes each,** for four weeks.
- **A weekly mix:** two pattern sessions, one practical systems or AI-flavored problem, one SQL session, one timed mock with a partner.
- **Spaced repetition:** redo any problem you struggled with three days later, and again ten days later.

Each session has the same structure:

1. **5 minutes:** restate the problem, list the edge cases, plan the approach and its complexity.
2. **25 to 35 minutes:** code aloud with a timer running.
3. **10 minutes:** test the edge cases, fix bugs, refactor for clarity.
4. **5 minutes:** log it.

## Keep a practice log

One line per problem in a file such as `practice.md`:

```text
2027-01-14 | LRU cache | hash map + doubly linked list | 31 min | forgot to remove evicted key from map | redo 01-17
2027-01-15 | merge intervals | sort + sweep | 18 min | clean | -
2027-01-16 | token-bucket limiter | lazy refill | 42 min | integer division lost tokens | redo 01-19
```

The log does two jobs. It drives spaced repetition (the "redo" column), and over a few weeks it shows your weak patterns. If "off-by-one in windows" appears four times, that's next week's drill.

## How to practice

- **Talk while you code,** even alone. Silence is a habit you'll carry into the interview.
- **Write tests first or straight after:** even a list of five assertions shows the habit and catches bugs.
- **Name the complexity** of every solution, for time and space.
- **Extract patterns, don't memorize solutions.** "Sliding window", "two heaps", "monotonic stack" transfer; a memorized answer doesn't.
- **Use AI as a coach, not a solver.** Ask it for a problem, a hint when you're stuck, a review of your edge cases. Write the code yourself: the goal is your fluency.

```warn header="Practice under interview conditions"
Practice at least some sessions in a plain editor without autocomplete, the way many interview tools work. If you only practice in your IDE, the first time you have to remember `Map.Entry.comparingByValue()` on your own will be in the interview.
```

## A worked pattern: the LRU cache

Requirements: `get(key)` and `put(key, value)` in O(1), evicting the least recently used entry when full. The approach: a hash map from key to node, plus a doubly linked list ordered by recency. A `get` moves the node to the front; a `put` adds at the front and, when full, evicts from the back. Edge cases: capacity 1, updating an existing key, a missing key.

The production discussion that makes an answer senior: thread safety (one lock, or sharding by key hash), memory bounds by size rather than count, TTL, a hit-rate metric, and why Redis approximates LRU by sampling instead of keeping an exact list. Java's `LinkedHashMap` with access order gives you LRU in a few lines; mention it, then build it by hand if the interviewer asks. The second task below asks you to build it.

## What interviewers probe

Prepare a sentence for each: time and space complexity, memory behavior, thread safety, failure handling, how you tested it, and what changes at 100 times the scale or with a new requirement.

## Summary

- Practice fluency under observation: correct, clean code while talking, on a timer.
- Pick one interview language (Java is a strong default) and learn its collections idioms by heart.
- Cover the ten core patterns, practical systems problems, AI-flavored problems and SQL.
- Run twenty structured sessions over four weeks, with spaced repetition and a weekly timed mock.
- Keep a practice log; it drives repetition and exposes your weak patterns.
- Use AI as a coach for hints and review, never as the author of your practice solutions.
