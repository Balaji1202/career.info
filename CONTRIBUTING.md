# Contributing

Thanks for helping. Every improvement, however small, makes the guide better for the next reader.

## Ways to help

- **Fix mistakes**: typos, broken links, advice that's out of date. Hiring practices and tools change, so "this no longer works" reports are especially valuable.
- **Improve explanations**: if something confused you, it will confuse others.
- **Add tasks**: exercises with example solutions are the most valuable part of each article.
- **Share what worked**: if you've changed role or level yourself, your experience of what helped and what didn't is exactly what an article needs. Open an issue with it.
- **Write new articles**: open an issue first describing the topic and where it fits, so we can agree on scope.

## Workflow

1. Fork the repository and create a branch.
2. Make your change.
3. Run `python3 tools/build.py` and check your page in the preview (see the README). The build must pass.
4. Open a pull request with a short description of what you changed and why.

## File format

### Parts and sections

Each part (top-level folder) and each section has an `index.md` whose first line is its title:

```markdown
# The resume
```

A part's `index.md` may also have a short introduction paragraph after the title.

### Articles

An article is a folder named `NN-slug` containing `article.md`. The number sets the order within the section; the slug must be unique across the whole guide.

`article.md` starts with the title as a level-1 heading. Use `##` and `###` for headings inside the article.

### Tasks

A task is a folder inside the article folder, named `N-task-name`, with two files.

`task.md` starts with metadata, a `---` line, then the task:

```markdown
importance: 5

---

# Three bullets for the ledger

Write three resume bullets for your ledger project...
```

`importance` goes from 1 to 5 and says how much the task matters for understanding the article.

`solution.md` contains an example solution, without a title. Most tasks in this guide have no single right answer, so a solution shows one good answer and explains what makes it good, so readers can judge their own.

### Links between articles

Link to another article by its slug, with the `info:` prefix:

```markdown
See [defensible claims](info:defensible-claims) and [the proof ladder](info:defensible-claims#the-proof-ladder).
```

Don't link with file paths or `.html` names: `info:` links keep working when articles move.

The sibling tutorials are linked with full URLs. Their projects are this guide's examples, and their topics are linked, not taught again:

```markdown
Your [ledger](https://balaji1202.github.io/systemsengineering.info/ledger.html) has a stress test...
```

- [java.info](https://balaji1202.github.io/java.info/): Java and Spring Boot.
- [systemsengineering.info](https://balaji1202.github.io/systemsengineering.info/): backend, distributed systems, and system design. The design method and the designs themselves live there; this guide covers the interview round.
- [aiengineering.info](https://balaji1202.github.io/aiengineering.info/): LLM applications, agents, and evals.

### Examples, scripts, and templates

This guide has very little code. Its examples are resume bullets, emails, scripts for a conversation, tables, and short documents. Put text the reader would copy or adapt in a fenced block, with `text` or `markdown` as the language, and quote longer sample documents with `>`:

```text
Hi Priya,

I read your team's post on moving order processing to an outbox...
```

### Diagrams

Use a diagram only where it explains better than text. Draw it as a hand-written SVG in the article folder, named `<slug>-<what>.svg` so file names are unique across the site, and reference it by file name. Keep it simple: a `viewBox`, `font-family="system-ui, sans-serif"`, no background, mid-gray `#888` for lines and text, and one accent, `#0d7a5f`.

### Callouts

For a side note or a warning, use a `smart` or `warn` block, with an optional header:

````markdown
```smart header="Start the internal route early"
The first fix you ship at work in your target area is the strongest evidence you have.
```

```warn
Never put the tutorials' numbers on your resume. Rerun the experiment and use yours.
```
````

## Writing style

The guide is written for **engineers changing role or level** who have done projects from the sibling tutorials. They're capable engineers; what they haven't done yet is present that work to strangers, run a search, or negotiate a move.

- **Don't assume the reader's background or target.** Never write "as a frontend developer" or "your move into backend". Build on an earlier article or on basic understanding any engineer has. A worked example may follow a named person making a specific move (Asha, a frontend engineer moving to backend; Noor, a QA engineer moving to backend; Ravi, a data engineer moving to AI engineering), as long as it's clearly their example. Vary the moves.

- **One idea at a time.** Introduce a concept, show an example, then explain it. Don't use a concept before the article that introduces it; if you must, link forward to it.
- **Short sentences, plain words.** Prefer "use" to "utilize".
- **Examples over advice.** A sample bullet, email, or script usually beats a paragraph of guidance. Show a weak version and a strong one, and say what changed.
- **Use the sibling projects.** Examples should come from the scheduler, the ledger, the Raft store, the outbox, the triage pipeline, the returns agent, or a realistic workplace (an orders endpoint, a checkout flow), not from generic placeholders.
- **Placeholders for numbers.** Where an example needs a measured result, put it in square brackets, like `p99 [331 → 116] ms`, so nobody copies it as their own.
- **Explain why, not only how.** Say what a technique protects against, and what it costs, before recommending it.
- **Point out traps.** Common mistakes deserve a `warn` callout.
- **End with a summary.** A `## Summary` section with a few bullet points closes each article.
- **American English spelling**, sentence-case headings, and the Oxford comma.

### Honesty rules for career writing

Career advice is easy to state with confidence and hard to verify. These rules keep the guide trustworthy:

- **No invented statistics.** No salary figures, response rates, "recruiters spend N seconds", or percentages of hiring managers who prefer anything, unless you cite a current, checkable source, and preferably not even then: such numbers vary by country and year and age quickly. Describe what to look for and how to find out instead.
- **Compensation is general and location-dependent.** Explain what to ask and how to compare. Say plainly that tax, equity, and employment law differ by country, and point readers to qualified professionals for their situation. Never give personalized financial, tax, or legal advice.
- **Never encourage misrepresentation.** No inflated titles, invented offers, borrowed numbers, or claims beyond the evidence. Every technique in the guide must work for an honest candidate.
- **Methods, not guarantees.** No article can promise an outcome. Frame advice as a method to try and adjust from feedback.
- **Respect confidentiality.** Examples must never suggest publishing an employer's code, data, or internal metrics.
- **Neutral and timeless.** Avoid "recently", "new", and "currently" unless tied to a date. Name platform features generally ("a setting that signals you're open to work") rather than by menu path, since those change.

## Code of conduct

Be kind and assume good intent. Review comments are about the text, not the person. Career changes are stressful, and contributors who share what didn't work for them are especially welcome.
