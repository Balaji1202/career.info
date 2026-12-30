1. "Led the migration of the checkout flow to React behind a feature flag, rolling out in four stages (1, 10, 50, 100 percent) with error-rate and conversion checks at each; no rollback needed."

   The interesting part for a backend reader is how you managed the risk of changing a revenue-critical path: staged rollout, metrics at each stage, a rollback plan.

2. "Cut product-page LCP at p75 on mobile from [3.9 s to 2.1 s] by removing two serial API calls, compressing the product payload from [410 KB to 90 KB], and adding cache headers to the catalog API."

   This is end-to-end performance: round trips, payload size, and HTTP caching are backend topics.

3. "Built live order tracking over server-sent events with reconnection and resume from the last event ID, replacing 2-second polling that made [N] requests per minute per open tab."

   Protocol choice, reconnection, and the load polling put on the server.

4. "Owned the design system's component API used by [6] teams: introduced versioning and a deprecation policy, and migrated all teams off two breaking changes without blocking a release."

   Versioning, deprecation, and adoption across teams are exactly the skills of API evolution.

Each rewrite follows the same move: find the part of the work that matters to the target role, here contracts, data, performance, or risk, and lead with it. For your own bullets, ask the same question of the role you're targeting.
