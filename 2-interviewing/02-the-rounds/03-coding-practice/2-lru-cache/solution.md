A hash map finds the node in O(1); a doubly linked list with two sentinel nodes keeps recency order and lets us unlink any node in O(1). The sentinels remove all the null checks at the ends of the list.

```java
import java.util.HashMap;
import java.util.Map;

public class LruCache<K, V> {
    private final class Node {
        final K key;
        V value;
        Node prev, next;
        Node(K key, V value) { this.key = key; this.value = value; }
    }

    private final int capacity;
    private final Map<K, Node> index = new HashMap<>();
    private final Node head = new Node(null, null);   // most recent after head
    private final Node tail = new Node(null, null);   // least recent before tail

    public LruCache(int capacity) {
        if (capacity < 1) throw new IllegalArgumentException("capacity must be >= 1");
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    public V get(K key) {
        Node node = index.get(key);
        if (node == null) return null;
        moveToFront(node);
        return node.value;
    }

    public void put(K key, V value) {
        Node node = index.get(key);
        if (node != null) {
            node.value = value;
            moveToFront(node);
            return;
        }
        if (index.size() == capacity) {
            Node lru = tail.prev;
            unlink(lru);
            index.remove(lru.key);
        }
        node = new Node(key, value);
        index.put(key, node);
        linkAfterHead(node);
    }

    public int size() { return index.size(); }

    private void moveToFront(Node node) {
        unlink(node);
        linkAfterHead(node);
    }

    private void unlink(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    private void linkAfterHead(Node node) {
        node.next = head.next;
        node.prev = head;
        head.next.prev = node;
        head.next = node;
    }

    public static void main(String[] args) {
        var cache = new LruCache<String, Integer>(2);
        cache.put("a", 1);
        cache.put("b", 2);
        check(cache.get("a") == 1, "get a");          // a is now most recent
        cache.put("c", 3);                             // evicts b
        check(cache.get("b") == null, "b evicted");
        cache.put("a", 10);                            // update keeps size
        check(cache.get("a") == 10 && cache.size() == 2, "update a");
        check(cache.get("missing") == null, "missing key");

        var one = new LruCache<String, Integer>(1);
        one.put("x", 1);
        one.put("y", 2);
        check(one.get("x") == null && one.get("y") == 2, "capacity 1");
        System.out.println("all tests passed");
    }

    private static void check(boolean ok, String name) {
        if (!ok) throw new AssertionError("failed: " + name);
    }
}
```

Run it with `java LruCache.java`:

```
all tests passed
```

The usual bug is in eviction: removing the node from the list but not from the map (or the reverse). The capacity-1 test catches it.

**Thread safety.** The simplest correct answer: make `get` and `put` `synchronized`. Note that `get` also writes (it moves the node), so a read-write lock doesn't help; both operations need exclusive access. Under heavy contention, shard: N independent caches, each with its own lock, chosen by `key.hashCode()`. The trade-off is that eviction becomes approximately LRU across the whole cache rather than exact, which is usually fine (Redis makes a similar trade-off by sampling). Caffeine is the production choice in Java when you're allowed a library.
