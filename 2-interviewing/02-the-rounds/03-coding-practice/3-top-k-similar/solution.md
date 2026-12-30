Keep a **min-heap of size k**: its root is the worst of the best k seen so far. Each new score goes in; if the heap grows past k, drop the root. At the end, sort the k survivors.

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.PriorityQueue;

public class TopK {
    record Chunk(String id, float[] vector) {}
    record Hit(String id, double score) {}

    static double cosine(float[] a, float[] b) {
        if (a.length != b.length) throw new IllegalArgumentException("dimension mismatch");
        double dot = 0, na = 0, nb = 0;
        for (int i = 0; i < a.length; i++) {
            dot += a[i] * b[i];
            na += a[i] * a[i];
            nb += b[i] * b[i];
        }
        if (na == 0 || nb == 0) return 0;               // define zero vectors as unrelated
        return dot / (Math.sqrt(na) * Math.sqrt(nb));
    }

    static List<Hit> topK(float[] query, List<Chunk> chunks, int k) {
        if (k <= 0) return List.of();
        // min-heap of size k: the root is the worst of the current best k
        var heap = new PriorityQueue<Hit>(Comparator.comparingDouble(Hit::score));
        for (Chunk c : chunks) {
            heap.offer(new Hit(c.id(), cosine(query, c.vector())));
            if (heap.size() > k) heap.poll();
        }
        var result = new ArrayList<>(heap);
        result.sort(Comparator.comparingDouble(Hit::score).reversed());
        return result;
    }

    public static void main(String[] args) {
        var chunks = List.of(
            new Chunk("returns-policy", new float[] {0.9f, 0.1f, 0.0f}),
            new Chunk("shipping-times", new float[] {0.1f, 0.9f, 0.0f}),
            new Chunk("refund-timing",  new float[] {0.8f, 0.3f, 0.1f}),
            new Chunk("gift-cards",     new float[] {0.0f, 0.2f, 0.9f}));
        float[] query = {1.0f, 0.2f, 0.0f};

        for (Hit h : topK(query, chunks, 2)) {
            System.out.printf("%s %.3f%n", h.id(), h.score());
        }
        System.out.println(topK(query, chunks, 0).size());    // 0
        System.out.println(topK(query, chunks, 10).size());   // 4
    }
}
```

Output:

```
returns-policy 0.996
refund-timing 0.980
0
4
```

**Complexity:** O(n·d) to compute the n similarities of d-dimensional vectors, plus O(n log k) for the heap and O(k log k) for the final sort. Memory is O(k) beyond the input.

Points to raise in an interview:

- **Zero vectors** have no direction; returning a score of 0 is a choice, so say it out loud.
- **Normalizing vectors once at indexing time** turns cosine into a plain dot product, which saves work on every query.
- **At scale you don't scan:** a vector index (HNSW, IVF) trades a little recall for much less work. See [vector search](https://balaji1202.github.io/aiengineering.info/vector-search.html).
- **Ties:** the heap doesn't order equal scores deterministically; if results must be stable, add the ID as a second sort key.
