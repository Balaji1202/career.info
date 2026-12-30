What went wrong:

- **Boxes before requirements.** Kafka was chosen in minute one, before anyone knew the scale, the delivery guarantees or the channels' priorities.
- **A technology debate instead of a property.** Thirteen minutes on Kafka versus RabbitMQ, without first naming the property needed (durable, replayable, ordered per user?).
- **Requirements arrived in minute 15**, and then didn't change the design.
- **The deep dive was chosen by the candidate, not the interviewer,** and it was the least interesting part. The interviewer's question at minute 40 shows what they wanted: failure handling.
- **No data model, no estimates, no failures.**

A better first ten minutes:

> "Let me start with requirements. Which channels: email, SMS, push? Are some notifications urgent, like a one-time password, and some bulk, like marketing? Do users have preferences and quiet hours? Is it OK to send a duplicate, or must it be exactly once from the user's point of view? Scale?"
>
> (10 million users, 50 million a day, OTPs must arrive within seconds, marketing can wait, duplicates are annoying but not dangerous.)
>
> "So about 600 per second on average. If marketing sends in bursts, peaks might be ten times that. OTPs need a separate fast path so a marketing burst can't delay them. Each channel's provider has its own rate limits and outages, so I'll put a queue per channel between our service and the senders: a slow SMS provider then only backs up SMS. Duplicates are tolerable, so at-least-once delivery with a dedup key per notification is enough. Let me sketch that, and then I'd like to spend the deep dive on provider failures and retries, unless you'd prefer something else."

That last sentence offers the interviewer the steering wheel. Compare with [notifications](https://balaji1202.github.io/systemsengineering.info/notifications.html).
