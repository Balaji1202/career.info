> "First I want to reproduce it. Is there a test or a load script? If not, I'll write a quick one: fire 50 concurrent requests with distinct questions, each containing a unique marker, and check that every response mentions its own marker."

*(Writes and runs it; 3 of 50 responses have another request's marker.)*

> "Reproduced: about 6 percent at 50 concurrent requests, none when I run them one at a time. That's the shape of shared mutable state between requests. Hypotheses, cheapest first: a field on a singleton handler, like a 'current question' or a reused `StringBuilder`; a shared prompt builder; a cache keyed by something that isn't unique per request. Let me look at the handler's fields."

*(Finds `private String lastQuestion;` set in `handle()` and read later when building the prompt.)*

> "Here it is. The handler is a single instance shared across threads, and it stores the question in a field. Two requests interleave, and one builds its prompt with the other's question. The fix is to keep it as a local variable passed down. Let me make that change, then rerun the load script."

*(Reruns: 0 of 50 mismatched, and repeats it a few times.)*

> "Clean across five runs. I'd add this concurrent test to the suite as a regression test, and I'd look for other mutable fields on shared handlers."

What's scored: reproduce first, say the hypotheses before looking, check the cheapest first, verify the fix with the same reproduction, and add a guard. See [synchronization](https://balaji1202.github.io/java.info/synchronization.html) if the bug class is unfamiliar.
