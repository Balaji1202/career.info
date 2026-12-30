An example for the returns agent:

````markdown
## Evidence

| Experiment | How to run | Result | What it shows |
|---|---|---|---|
| Eval suite | `npm run evals` | [N]/[M] cases pass; full report in `evals/report.html` | Behavior on normal, edge, and hostile emails |
| Crash at every step | `npm run chaos` | Killed after each tool call, [K] times; [0] double refunds, [0] duplicate emails | Checkpoints and idempotency keys survive restarts |
| Prompt injection set | `npm run evals -- --tag injection` | [N] attempts, [0] refunds to the wrong order or amount | Limits enforced in code, not in the prompt |
| Approval threshold | `npm test -- approvals` | Refunds over the threshold always wait for a manager | The rule is in the tool, not the prompt |
| Regression caught | PR #[14] | CI failed on a prompt change that skipped the confirmation email | Evals block bad merges |

The numbers are from my run on [date] with model [model ID]; see `evals/README.md`.

### What I wouldn't trust yet

The eval set has [M] cases, written by me, so it reflects the emails I could
imagine. Pass rates on a set this small move several points with one case.
The payments and email services are fakes, so I haven't tested real provider
errors or timeouts. And I haven't measured how the agent behaves when the
model is slow or rate-limited for long periods.
````

For an AI system, evidence has two halves:

- **The model's judgment**, measured statistically by an eval set, with its size stated and its limits admitted.
- **The guarantees in code**, which don't depend on the model at all: idempotency, approval thresholds, ownership checks. These you can test deterministically, and they're often the more convincing evidence, because they hold even when the model is wrong.
