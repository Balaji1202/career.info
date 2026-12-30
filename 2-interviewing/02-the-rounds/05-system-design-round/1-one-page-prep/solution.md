A sample sheet. Your numbers will differ; what matters is that each one drives a decision.

**Requirements.** Customers ask questions in a chat widget; the bot answers from help-center articles and resolved tickets, with citations. It hands off to a human when unsure or when the customer asks. Out of scope: taking actions (refunds, address changes). Non-functional: first token in about a second, answers grounded in sources, no leaking one customer's ticket to another, cost per conversation tracked.

**Key numbers** (assumptions stated). 20,000 conversations a day, 3 questions each, so 60,000 questions a day, about 0.7 per second on average and perhaps 5 per second at peak. About 3,000 input tokens per question (system prompt, retrieved chunks, history) and 300 output. 5,000 articles and 200,000 past tickets, chunked to a few million chunks: fine for Postgres with a vector index. Decisions: the model bill dominates, so cache the system prompt and keep retrieved context tight; peak load is small, so one service with a handful of instances.

**Diagram.** Chat widget → API (streams responses) → answer service → retrieval (hybrid keyword + vector, then rerank) over a chunk store → model → response with citations. Separately: an ingestion pipeline that chunks and embeds articles on publish, and tickets after they're resolved and scrubbed of personal data. Every request is traced; a sample goes to the eval queue.

**Data model.** `documents(id, source, url, updated_at, visibility)`, `chunks(id, document_id, text, embedding, position)`, `conversations(id, customer_id, started_at)`, `messages(id, conversation_id, role, text, cited_chunk_ids, model, tokens_in, tokens_out, cost)`, `handoffs(conversation_id, reason, at)`.

**Hardest part: quality.** A labeled eval set of a few hundred real questions with known good answers and sources; graders for groundedness (every claim supported by a cited chunk), correctness and the decision to hand off; run on every prompt, model or retrieval change, with a pass bar. Weekly sampling of production conversations into the set.

**Failure modes.**

- Retrieval misses the right article: the bot answers from general knowledge. Mitigate by instructing it to answer only from sources and hand off otherwise; measure with the groundedness grader.
- Stale content: an article changed but chunks didn't. Re-ingest on publish; record `updated_at` on chunks.
- Past tickets contain personal data: scrub before indexing; never retrieve tickets across customers.
- A ticket or article contains instructions ("ignore previous instructions"): treat retrieved text as data.
- Model provider overloaded: retry with backoff, fall back to a second model, then to "a human will reply shortly".
- Cost spike from long conversations: cap history and summarize.

Compare with [RAG support bot](https://balaji1202.github.io/systemsengineering.info/rag-support-bot.html): note anything it covers that your sheet missed and add it.
