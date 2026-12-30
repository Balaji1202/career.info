importance: 4

---

# Top-k by cosine similarity

Given a query vector and a list of chunks, each with an ID and a vector, return the k chunks most similar to the query by cosine similarity, best first.

Write it in Java in O(n log k) time using a heap, not by sorting all n results. Handle k = 0, k larger than the number of chunks, and a zero vector. State the complexity.
