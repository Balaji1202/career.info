# Find a problem

An orders page shows a spinner for two seconds on every visit. A test suite fails one run in ten, and everyone clicks "retry". A support team copies the same three fields from one tool into another forty times a day. Each of these is a workaround: work done in one place to make up for a problem somewhere else.

The person who fixes such a problem is the person who gets more work of that kind. That's the first step of the internal route: find a problem in the area you want to move into, one you can see from where you sit now, measure it, and choose the right one to fix first. This article shows how.

You don't need to have finished the sibling tutorials to do this. A first fix can start as soon as you can read the relevant evidence, whether that's a query plan, a test log, or a ticket queue.

## Look for workarounds

Start from the work you already touch, and ask what it compensates for:

- **Code that defends against another system**: retries, caches, timeouts, and special cases around one service or one dependency.
- **Manual steps**: someone copies, rechecks, or relabels data by hand because a system doesn't do it.
- **Tolerated failures**: flaky tests, alerts everyone ignores, a job that's rerun every Monday.
- **Questions that keep coming back**: the same ticket category, the same question in a team channel.

Each one points at a problem in a neighboring area, with evidence already attached. For a QA engineer moving toward site reliability, the flaky suite points at test infrastructure. For a support engineer moving toward backend work, a recurring ticket category points at an endpoint. For a data engineer moving toward AI engineering, the manual labeling step points at a classification model that could do the first pass.

## An example: smells in client code

Asha is a frontend engineer at an online store, and she wants to move into backend work. Her richest source of workarounds is the client code, where the page makes up for the API. She opens the team's frontend code and the browser's Network panel, and looks for seven smells:

1. **Loading spinners that last more than a second.** Which request is behind each one, and why is it slow?
2. **Client-side joins.** The page calls `/users`, then `/orders?userId=...`, then `/products?ids=...`, and stitches the results together. That's several round trips where one well-designed endpoint would do, and it's the client-side version of an [N+1 query](https://balaji1202.github.io/systemsengineering.info/n-plus-one.html).
3. **Over-fetching.** The response has forty fields, and the page uses three. Large payloads cost time on mobile networks, and money.
4. **Polling.** `setInterval(fetchStatus, 2000)` hammers the server to simulate push. [Server-sent events](https://balaji1202.github.io/systemsengineering.info/server-sent-events.html), a WebSocket, or a smarter endpoint may fit better.
5. **Retries and defensive code around one particular endpoint.** "This one sometimes returns 500."
6. **Pagination hacks.** Fetching everything and slicing on the client, or offset pagination that gets slower the further a user scrolls (see [pagination](https://balaji1202.github.io/java.info/pagination.html)).
7. **Error handling that can't do better because the error is poor.** The API returns `500` with no body, or the same status for very different problems, so the screen can only say "Something went wrong".

Then she looks at the data. Monitoring, whether that's an APM tool, error tracking, real-user monitoring, or just the Network panel, shows the slowest endpoints, the most error-prone ones, and the ones called most often. The rest of this article follows her case, because it's easy to measure; the steps are the same for any move.

## Turn a hunch into evidence

"This endpoint is slow" gets a shrug. "This endpoint's p95 is 1.4 seconds on the account page, which gets 60,000 views a week" gets a ticket. For each candidate, collect:

- **Latency**: p50, p95, and p99 for the endpoint, from your APM or logs.
- **Error rate**: what fraction of calls fail, and with which status codes.
- **Frequency**: calls per minute, and from how many screens.
- **User impact**: which journey it affects, such as checkout or search, and how many users go through it.
- **Cost**: payload size, requests per page load, extra client complexity, or hours of manual work.
- **A baseline**: a screenshot of the waterfall, or a HAR file exported from your browser's developer tools, that you can show in a document.

If you have no APM access and the problem shows up in a web page, as Asha's does, you can measure from the browser. In the console, this reads the timings of requests the page made:

```js
performance.getEntriesByType("resource")
  .filter((e) => e.name.includes("/api/orders"))
  .map((e) => ({
    url: e.name,
    total: Math.round(e.duration),
    wait: Math.round(e.responseStart - e.requestStart),
  }));
```

`wait` is roughly the time to first byte: the time from sending the request until the first byte of the response arrived. Most of it is usually time spent on the server. Run it over several page loads and look at the spread, not just one value.

```smart header="Ask for Server-Timing"
If the backend can add it, a `Server-Timing` response header reports how long the server spent on each part of a request: database, cache, downstream calls. Browsers show it in the request's timing details in the Network panel. It gives you evidence about the inside of the backend without needing access to it, and it's a small, useful change to propose on its own.
```

## Choose well

Your first fix needs to succeed, because it's what earns trust for the second. Prefer a problem that is:

- **Measurable.** There's a number that can move.
- **Contained.** One endpoint, one query, one cache, not a redesign.
- **Within your reach.** You can understand it, change it, and ship it, with a friendly engineer from that area reviewing.
- **Valued by someone.** A product manager, a support team, or a tech lead will notice when it's fixed.
- **Safe.** Not the payments core, and not a system with a history of outages. Build confidence on lower-risk ground first.

Avoid rewrites, politically sensitive systems, and anything that needs six teams to agree.

## Keep an evidence log

While you investigate, keep a table. Three or four rows is plenty.

| Candidate | Evidence | User impact | Effort | Risk | Priority |
|---|---|---|---|---|---|
| `GET /api/orders` slow | p95 1.4 s, p99 3.8 s; 22% of requests over 1 s | Account page spinner for 1 to 4 s; 60,000 views a week | Small: likely a missing index or N+1 | Low | High |
| Dashboard polls status every 2 s | 30 requests per minute per open tab | Server load; battery on mobile | Medium: needs an event stream | Medium | Medium |
| Search returns 500 for some inputs | 1.2% of searches fail, mostly one status | Lost searches; confusing errors | Small to medium | Low | High |

(These numbers are an example of the kind of evidence to collect, not a benchmark.)

Pick the one with the best combination of impact and tractability. Write down why you chose it and why you didn't choose the others: that reasoning goes straight into [your proposal](info:proposals).

## Talk to the owner first

Before you write anything, spend twenty minutes with the person who owns that part of the system, or an engineer on your team who works in it. Ask; don't accuse.

- "I noticed the orders endpoint has a p95 of 1.4 seconds on the account page. Do you know why? Is that known?"
- "Is there a reason the page needs three calls? Is there an endpoint that returns this in one?"
- "If I wanted to help fix it, who should review it, and what would you want to see first?"

You'll often learn the real cause, find out that someone's already working on it, or discover a constraint that saves you a week. You'll also make an ally, and allies approve proposals.

```warn header="Symptoms, not people"
"The backend is slow" starts an argument. "The page waits 1.4 seconds for this call, and here's the trace" starts a fix. The engineers who own that service probably know it has problems, and may have been asking for time to fix them. Your evidence can be their argument too.
```

## Write one sentence

End with one sentence that will become the summary of your proposal:

> Today, **X** takes **Y** for **Z** users. I believe we can reach **W** by doing **V**.

For example: "Today, the account page waits a p95 of 1.4 seconds for `GET /api/orders`, for about 60,000 views a week. I believe we can reach a p95 under 300 ms by adding an index and removing an N+1 query."

## What goes wrong

- **Picking what's annoying rather than what's measured.**
- **Blaming people.**
- **Choosing a problem too big to finish**, and spending six weeks with nothing shipped.
- **Skipping the conversation**, and proposing something already in progress or impossible.
- **No baseline**, so you can never show the improvement.

## Summary

- Workarounds (defensive code, manual steps, tolerated failures, recurring questions) point at real problems in a neighboring area. In client code, look for spinners, client-side joins, over-fetching, polling, retries, pagination hacks, and poor errors.
- Turn each hunch into evidence: latency percentiles, errors, frequency, user impact, cost, and a baseline.
- For problems that show up in a web page, measure from the browser if you have to, and ask for `Server-Timing`.
- Choose a first problem that's measurable, contained, within reach, valued, and safe.
- Keep an evidence log and write down why you chose.
- Talk to the owner before writing anything. Describe symptoms, not people.
- Finish with one sentence: today X takes Y for Z; we can reach W by doing V.
