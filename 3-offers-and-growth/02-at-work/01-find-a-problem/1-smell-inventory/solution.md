An example inventory, from a web store's client code:

1. Account page: three calls (`/me`, `/orders`, `/orders/{id}/items` per order) stitched on the client. *(client-side join, N+1 across HTTP)*
2. Order tracking: polls `/shipments/{id}` every 3 seconds while the tab is open. *(polling)*
3. Product search: `try`/`catch` with two retries around `/search`. *(defensive code)*
4. Admin orders table: fetches all orders and paginates in the browser. *(pagination hack)*
5. Checkout: shows "Something went wrong" for every `400` from `/cart/checkout`, because the body is empty. *(poor errors)*
6. Product page: `/products/{id}` returns [180] KB including all reviews; the page shows three. *(over-fetching)*

Evidence log for the top three:

| Candidate | Evidence | User impact | Effort | Risk | Priority |
|---|---|---|---|---|---|
| Account page N+1 | [9] requests per load; `wait` p95 [850] ms on `/orders` over [20] loads | Spinner on every account visit | Small to medium: new endpoint or `?include=items` | Low | High |
| Checkout errors | [3] different failure reasons, all `400` with no body | Users can't tell an expired card from an empty stock | Small: error body with a code | Low, but touches checkout | Medium |
| Admin pagination | Loads [12,000] orders, [6] MB | Internal users only; slow, but tolerated | Medium | Low | Low |

**Why the account page:** it's the most visible and the most measurable: the number of requests and the waiting time will clearly move. It's contained to two endpoints, and the backend owner can review it. Checkout errors are valuable, but checkout is the riskiest place for a first change; I'll propose it second, with the trust from the first. Admin pagination affects few people.

**The sentence:** "Today, the account page makes [9] requests and waits a p95 of [850] ms on `/orders` for every visit. I believe we can reach 2 requests and a p95 under [250] ms by returning order items with the orders in one query."
