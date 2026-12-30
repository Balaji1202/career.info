| Dimension | Score | Evidence |
|---|---|---|
| Requirements | 2 | Two questions; missed permissions, freshness, and what a good answer is. |
| Estimates | 2 | Reasonable number (about 50,000 questions a day, under 1 per second on average) that drove nothing. |
| Structure | 3 | Clear flow, but jumped to drawing early. |
| API and data model | 2 | No schema; documents, chunks and their permissions never written down. |
| Architecture | 4 | Coherent, with the main path traced. |
| Depth | 4 | Chunking was well reasoned, though not the riskiest part. |
| Failure thinking | 1 | No failures discussed. |
| Trade-offs | 3 | Some, within chunking. |
| Quality and evals | 1 | Not mentioned. |
| Communication | 4 | Calm, checked in. |
| Honesty | 3 | "We'd add auth" was vague rather than an honest "I haven't thought about that yet; let me". |

The biggest miss is **permissions**: in an internal assistant, "who may see which document" is the hardest problem, and the requirements questions never surfaced it. The fix is to filter retrieval by the asker's permissions, not to add authentication at the front door ([document search](https://balaji1202.github.io/systemsengineering.info/document-search.html)).

Three improvements:

1. **A requirements checklist for AI prompts** that always includes: who may see what, freshness, what counts as a good answer, and what happens when the answer isn't there.
2. **Make every estimate end in a decision:** "under one question per second, so a single small service is fine; the real cost is model tokens".
3. **Reserve the last ten minutes** for failures and evals, and say how quality would be measured, even briefly.
