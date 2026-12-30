Asha's version:

> Thanks for making time. I wanted to talk about where I'd like to grow, and something I think could help the team at the same time.
>
> You know I've been learning backend and systems work on the side for a while. I've built a few things, like a job scheduler and a ledger, and tested them pretty hard. But the reason I wanted to talk now is something I found in our own product. The account page is slow, and I dug into why: most of the time is one endpoint, `GET /api/orders`, at about 1.4 seconds at p95. There's an N+1 pattern in it. I talked to Sam, and we think it's fixable with a small, reversible change.
>
> So my ask is pretty specific: I'd like to spend about a day a week for the next two sprints on the orders service, starting with that fix, with Sam reviewing. I've thought about how to keep the checkout redesign on track. Can I show you what I've got?

What a recording usually reveals:

- **Too much preamble.** Most first attempts spend a minute apologizing or explaining the history. Get to the team's problem in the first thirty seconds.
- **The ask is hidden.** Say it plainly, once, with the numbers in it.
- **No pause.** End with a question and then stop, so your manager can respond.

The structure is: what you want to talk about, the team's problem with one number, the specific ask, and a question. Your side projects get one sentence; the page has the rest.
