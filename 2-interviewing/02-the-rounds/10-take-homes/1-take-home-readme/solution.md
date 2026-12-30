````markdown
# Manuals Q&A

Answers questions about the 120 product manuals, citing manual and page.

## Run it

    cp .env.example .env        # add your ANTHROPIC_API_KEY
    docker compose up           # Postgres 18 with pgvector, and the service on :8080
    ./ingest.sh                 # chunks and embeds the manuals (about 4 minutes)

    curl -s localhost:8080/ask -d '{"question":"How do I descale the C200?"}'

Tests: `./mvnw test`. Eval: `./eval.sh` (about 2 minutes).

## Design

- **Chunking:** by page, split further at about 500 tokens with 50 overlap. Pages are the citation unit, so chunks never span pages.
- **Retrieval:** hybrid: Postgres full-text plus vector similarity, merged with reciprocal rank fusion, top 8. Vector-only missed exact model numbers like "C200".
- **Answering:** one model call with the 8 chunks, instructed to answer only from them, cite `[manual, page]`, and say "not in the manuals" otherwise.
- **Failures:** retries with backoff on rate-limit and overload errors; a 30-second timeout; a malformed citation is dropped rather than shown.

## Results

30 questions I wrote from the manuals (in `eval/questions.json`), including 5 whose answer isn't in any manual.

| | Result |
|---|---|
| Correct answer with a correct citation | 22 / 30 |
| Correctly said "not in the manuals" | 4 / 5 |
| Median latency / p95 | 2.1 s / 3.8 s (my laptop, 30 runs) |
| Cost per question | about $0.01 at the model's list price |

Failures: 3 questions needed two manuals combined; 2 asked about tables, which the PDF extraction flattened badly. Details in `eval/failures.md`.

## What I skipped

Authentication, streaming responses, re-ingestion when a manual changes, and a reranker (I'd try one next, as most misses were retrieval).

## AI assistance

I used an AI assistant for the Docker Compose file and test boilerplate. Retrieval, prompting and the eval are my own.
````

Every number in a real README must come from your actual runs; the ones here are illustrations. Note the shape: one command to run, decisions with reasons, results with the eval's size and source, honest failures, what was skipped, and a statement about AI use.
