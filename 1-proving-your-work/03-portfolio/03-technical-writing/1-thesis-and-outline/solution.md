**Title:** What 24 test cases told me about my LLM pipeline

**Thesis:** I built a small eval set for a support-ticket triage pipeline expecting it to measure the model. Instead, most failures pointed at my own specification: a labeling guide with gaps, and a prompt that didn't say what the guide said. Classifying each failure (spec gap, ambiguous label, model error) before fixing anything changed what I fixed, and showed which failures were worth fixing at all.

**Outline:**

1. **Opening.** The pipeline, the eval run, and the surprise: of the failures, most weren't the model's fault. *(Numbers from `evals/report-v1.html`.)*
2. **Setup.** What the pipeline does; link to the repo; the 24 cases and their tags. *(Table of tags from `evals/cases.json`.)*
3. **The first run.** Field scores and judge results. *(Report v1.)*
4. **Sorting the failures.** The three kinds, one example each: wrong-item deliveries sent to returns (spec gap), "sent it back, where's my refund?" (ambiguous label), a made-up product dimension (model error). *(Diagram: failure → kind → fix.)*
5. **Fixing in the right order.** Spec gaps first, then decisions on ambiguous labels, then model errors; the re-run. *(Report v2, `PROMPT_VERSION` history.)*
6. **Takeaways.** Write the labeling guide before the prompt; classify before fixing; some boundaries aren't worth fixing.
7. **Limitations.** 24 cases written by me; one case moves accuracy about 4 points; a single model and date; the judge itself is a model.
8. **Reproduce it.** `npm run evals`; the model ID and date.

Every number in the outline has a source. If one doesn't, that's the first thing to fix before writing.
