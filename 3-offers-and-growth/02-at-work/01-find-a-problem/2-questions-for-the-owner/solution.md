**The message:**

> Hi Sam, I've been looking at why the account page feels slow, and I think part of it is `GET /api/orders` (I've got some numbers from the Network panel and APM). Could I grab 20 minutes this week to ask you about it? I'd like to understand it before I suggest anything.

**The questions, in order:**

1. "Here's what I'm seeing: p95 of 1.4 seconds, mostly time to first byte. Is that something you already know about?" *(Share evidence, then ask. Lets Sam tell you what they know before you guess.)*
2. "Do you know what it spends the time on?" *(Sam may know the cause in one sentence.)*
3. "Is there a reason the page needs three calls? Would an endpoint that returns orders with their items make sense?" *(Tests your idea without proposing it as a decision.)*
4. "If I wanted to help fix it, what would you want to see first, and would you be up for reviewing it?" *(Turns the owner into a reviewer and ally.)*

**If Sam says it's on the list:**

> That makes sense. Would it help if I took it on, with you reviewing? I've got the baseline numbers already, and I'd write up a one-page plan for you to look at before touching any code.

"It's on the list" often means "we know, and we don't have time". Offering to do the work, under the owner's review and on their terms, turns a known problem into a shipped fix, and makes the owner look good too. If it really is already in progress, offer your evidence to whoever's doing it, and go back to your evidence log for the next candidate.
