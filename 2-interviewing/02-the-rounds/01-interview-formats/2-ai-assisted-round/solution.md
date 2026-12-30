The assistant writing code fast is the starting point, not the result. What's scored is how you specify, check and improve it:

1. **Clarify before prompting.** What counts as a token here (a real tokenizer, or whitespace words as a stand-in)? Can M be greater than or equal to N? What happens with an empty document, or one shorter than N? Should chunks break on sentence boundaries if possible?
2. **Give the assistant a precise specification**, including those edge cases, rather than the one-line prompt.
3. **Read the generated code line by line, aloud.** Look for the classic bugs: an infinite loop when M ≥ N (the window never advances), an off-by-one that drops the last few tokens, overlap computed from the wrong end.
4. **Write tests yourself**, or have the assistant write them and then check that each test asserts something meaningful: empty input, input shorter than N, exactly N, N + 1, M = 0, M = N − 1, and that every token appears in at least one chunk.
5. **Run them,** fix what fails, and explain each fix.
6. **Discuss the production side:** using the real tokenizer of the model you'll embed with, keeping chunk metadata (document ID, offsets) for citations, and how chunk size affects retrieval quality ([Chunking](https://balaji1202.github.io/aiengineering.info/chunking.html)).

If the assistant's code was already correct, say so and show how your tests prove it. Catching a real bug it made is the strongest signal you can give in this format.
