# The technical screen

Technical screens for backend, platform, and applied AI roles usually ask you to implement a small piece of real logic: a rate limiter, an LRU cache, a log parser, a retry wrapper, a scheduler. The test isn't memorized tricks. It's whether you can clarify a problem, choose a data structure, write correct code in about forty-five minutes, and test it, all while explaining what you're doing.

[Coding practice](info:coding-practice) built the fluency. This article is about the forty-five minutes themselves.

## The structure of a good forty-five minutes

1. **Clarify (3 to 5 minutes).** Inputs, outputs, scale, edge cases, concurrency, and "what should happen when it fails?". Say your assumptions aloud and write them at the top of the editor.
2. **Approach (about 5 minutes).** Propose a simple solution and its complexity, mention a better one if there is one, and ask which the interviewer wants you to implement.
3. **Code (about 20 minutes).** Write the simple, correct version first with clear names. Narrate decisions, not keystrokes: "I'll keep a map from key to node so lookups are constant time."
4. **Test (about 10 minutes).** Walk through one example by hand, then the edge cases: empty, one element, duplicates, the maximum size. Run the code if the tool allows it.
5. **Extend (about 5 minutes).** Concurrency, persistence, memory limits, and what changes at a hundred times the scale.

Write the simple version first. A working solution earns most of the credit and gives you something to improve. An unfinished optimal solution earns very little.

## A walkthrough

Here's how the phases sound on a problem from an AI platform team:

> *"Calls to our model provider are limited to a number of tokens per minute. Write something that our services call before each request, to decide whether the request can go now."*

**Clarify.** "Is the limit on tokens, not requests? Do we know the token count before the call? It might be an estimate. Is this per process, or shared across many instances? Should a caller wait, or get an immediate yes or no? What if one request needs more tokens than the whole minute's budget?" Suppose the interviewer says: tokens, estimated in advance, one process, an immediate yes or no, and reject oversized requests.

**Approach.** "A token bucket: capacity equals the per-minute limit, refilled continuously at limit/60 per second. I'll refill lazily on each call, from the time elapsed since the last one, so there's no background thread. Each call is O(1). A sliding-window log would be more exact at window edges but needs memory per request; I'd start with the bucket."

**Code.** The whole thing is short:

```java
public class TokenBudget {
    private final long capacity;        // max tokens available at once
    private final double refillPerNano; // tokens added per nanosecond
    private double available;
    private long lastRefill;

    public TokenBudget(long tokensPerMinute) {
        this.capacity = tokensPerMinute;
        this.refillPerNano = tokensPerMinute / 60_000_000_000.0;
        this.available = tokensPerMinute;
        this.lastRefill = System.nanoTime();
    }

    /** Takes {@code tokens} from the budget if enough are available. */
    public synchronized boolean tryAcquire(long tokens) {
        if (tokens > capacity) throw new IllegalArgumentException("request larger than budget");
        long now = System.nanoTime();
        available = Math.min(capacity, available + (now - lastRefill) * refillPerNano);
        lastRefill = now;
        if (available < tokens) return false;
        available -= tokens;
        return true;
    }
}
```

While writing it, say why `synchronized` is there ("many request threads will call this"), and why the refill uses `nanoTime` ("it's monotonic; wall-clock time can jump backwards").

**Test.** "With a budget of 10,000: take 6,000, which succeeds; take 6,000 again, which fails because only about 4,000 are left; take 4,000, which succeeds. Then an oversized request, which throws. To test refill without sleeping, I'd inject a clock instead of calling `nanoTime` directly."

**Extend.** "Across many instances, this local bucket isn't enough. I'd either split the budget per instance, which is simple but wastes capacity, or keep the bucket in Redis with an atomic script. Because the token counts are estimates, I'd reconcile with the actual usage the API returns and adjust. And when the provider still says we're over the limit, the caller should back off and honor `Retry-After`."

That last part is where the sibling projects pay off: [aiengineering.info](https://balaji1202.github.io/aiengineering.info/api-errors.html) covers how these APIs fail, and [systemsengineering.info](https://balaji1202.github.io/systemsengineering.info/rate-limiter-service.html) covers how to share a limit across machines.

## What makes an answer senior

The same problem can be answered at different levels. Senior answers tend to show four things:

- **Concurrency questions, asked early.** "Is this called from many threads? Then I'll guard it with a lock, and shard it if contention shows up."
- **Failure and idempotency** where relevant. "If the caller retries after a timeout, will we count the tokens twice?"
- **Data structures chosen with reasons.** Not "a hash map", but "a hash map, because every operation starts with a lookup by key".
- **Tests written during the interview.** Even three assertions show the habit.

## Choosing your language

Most companies let you choose. Use the one you're fastest and most correct in and have practiced in ([Coding practice](info:coding-practice)). Check beforehand what the interview tool supports and whether it can run code; some can't, and then your hand-tracing has to be careful.

## AI-assisted rounds

Some companies now allow or expect an AI coding assistant in the coding round. Follow the rules they state exactly; if none are stated, ask. When an assistant is allowed, what's being judged shifts: how precisely you specify the task, whether you read and understand every generated line, whether you catch its mistakes, and whether you test the result. Accepting generated code without reading it is the fastest way to fail this format. [Interview formats](info:interview-formats) has an exercise on it.

## When you get stuck

Getting stuck is normal and the interviewer has seen it many times. What they watch is what you do next:

- **Say where you are:** "I have the refill working; I'm unsure how to handle requests larger than the bucket."
- **Go back to a small example** and work it by hand.
- **Simplify:** solve a smaller version first, such as one thread or no expiry.
- **Ask a targeted question,** not "can you give me a hint?" but "is it OK to assume keys fit in memory?"

When you hit a bug, use a routine instead of staring: reproduce it on the smallest input, print the state, fix one thing, and rerun the example.

## What goes wrong

- **Silence while thinking.** Narrate, even if it's "I'm considering two options."
- **Coding before clarifying,** and solving the wrong problem well.
- **Chasing the optimal solution** and never finishing a working one.
- **Not testing** until the interviewer asks.
- **Panicking at a bug** instead of using the debug routine.
- **An unfamiliar environment.** Practice in a plain editor like the one the company uses.

## Summary

- Five phases: clarify, approach, code, test, extend. Write the simple correct version first.
- Narrate decisions, not keystrokes; write assumptions at the top of the editor.
- Senior signals: early concurrency questions, failure and idempotency, reasoned data structures, tests written in the interview.
- In AI-assisted rounds, your specification, review and testing of generated code is what's scored.
- When stuck, say where you are, return to a small example, simplify, and ask a targeted question.
