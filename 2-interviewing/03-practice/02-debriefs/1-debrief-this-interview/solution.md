```text
Company / stage / format:   [Company], onsite, system design, 45 min
Interviewer (role):          Engineer on the agents team

Questions asked:
  1. Design an agent that books meetings on people's calendars
  2. How do you stop double-booking? Follow-up: the calendar is an external API
  3. How would you know it works?
  4. Latency of the booking flow

What went well:
  - Clear high-level diagram
  - Latency discussion in the last ten minutes

Where I struggled, and why:
  - Double-booking with an external API (knowledge): I reached for database
    transactions, which don't cover a third-party system. Should have said:
    idempotency key on the create call; re-check availability just before
    booking; a tentative hold then confirm, if the API supports it; and
    detect and resolve conflicts after the fact
  - "How do you know it works?" (process): answered with unit tests and
    missed evals entirely: a set of realistic booking requests, including
    ambiguous ones ("next Tuesday afternoon"), graded on the booking made

What I'd do differently:
  - Treat every external side effect as idempotent from the start, and say so
  - Answer "how would you know it works" with evals first, then tests

Action items:
  - Reread idempotency and compensation in aiengineering.info (2 hours)
  - Add "external side effects: idempotency, re-check, compensation" and
    "quality: evals" to my design checklist
  - Practice the action-agent design aloud, timed, this week

Signals about the team:
  - Just rebuilt their agent framework from scratch: ask why, and whether
    it's maintained by the team I'd join
  - I didn't ask about evals: ask in the next round how they test agent changes
```

The two struggles are both knowledge gaps with known fixes: [idempotency](https://balaji1202.github.io/aiengineering.info/idempotency.html), [compensation](https://balaji1202.github.io/aiengineering.info/compensation.html) and [first eval](https://balaji1202.github.io/aiengineering.info/first-eval.html). If "evals missing from my answer" shows up in another debrief, it's a pattern worth a dedicated drill.
