# career.info

A free, open-source guide for engineers **changing role or level**: turning what you've built into evidence, a resume, and a portfolio; preparing for every interview round; reading, negotiating, and choosing offers; and growing in the job you have or the one you take.

It's for any engineer moving to a different kind of work, a different team, or the next level, who has worked through projects in the sibling tutorials ([the path](https://balaji1202.github.io/productengineering.info/the-path.html) shows how they fit together):

- [java.info](https://balaji1202.github.io/java.info/): Java, Spring Boot, databases, Docker, and CI.
- [systemsengineering.info](https://balaji1202.github.io/systemsengineering.info/): servers, databases, distributed systems, operations, and system design.
- [aiengineering.info](https://balaji1202.github.io/aiengineering.info/): LLM APIs, retrieval, agents, and evals.
- [productengineering.info](https://balaji1202.github.io/productengineering.info/): business problems, AI product architecture, and owning outcomes.
- [codingwithagents.info](https://balaji1202.github.io/codingwithagents.info/): working with AI coding agents.

Those teach the work. This guide teaches how to prove it, be interviewed on it, and be paid and promoted for it. Its examples use the sibling projects: the durable task scheduler, the ledger, the Raft key-value store, the triage pipeline, and the returns agent.

It's organized in three parts:

1. **Proving your work**: an evidence file, defensible claims, the resume, a portfolio a stranger can verify, technical writing, and an online presence.
2. **Interviewing**: the search as a system you can measure, every round from the recruiter screen to system design and behavioral interviews, and practice with feedback.
3. **Offers and growth**: reading, negotiating, and choosing offers, and the internal route: finding a problem at work in the area you want to move into, proposals, talking to your manager, shifting your work, transfers, promotion packets, and your first 90 days.

Every article is short, builds on the previous ones, and ends with a summary. Most end with tasks, things you write or do, each with an example solution.

The guide makes no claims about hiring statistics or salaries: those change by country and year, and most published figures can't be checked. Advice about compensation is general and depends on where you live.

The structure is modeled on [javascript.info](https://javascript.info) ([source](https://github.com/javascript-tutorial/en.javascript.info)) and its siblings [java.info](https://github.com/Balaji1202/java.info), [aiengineering.info](https://github.com/Balaji1202/aiengineering.info), and [systemsengineering.info](https://github.com/Balaji1202/systemsengineering.info).

## Repository layout

```
1-proving-your-work/            Part 1
  index.md                      part title and introduction
  02-resume/                    a section
    index.md                    section title
    02-resume-bullets/          an article; its slug is "resume-bullets"
      article.md                the article
      1-three-ledger-bullets/   a task
        task.md
        solution.md
2-interviewing/                 Part 2
3-offers-and-growth/            Part 3
tools/                          site builder
```

The numbers in folder names set the order. The part after the number is the article's **slug**, used in links: `[Resume bullets](info:resume-bullets)`.

## Previewing locally

You need Python 3.10+.

```bash
pip install -r tools/requirements.txt
python3 tools/build.py
python3 -m http.server -d build
```

Then open http://localhost:8000. The build fails if two articles share a slug or an `info:` link points to an article that doesn't exist.

## Publishing

The site is built and deployed to GitHub Pages by `.github/workflows/deploy.yml` on every push to `main`. Pull requests run the same build as a check.

## Contributing

Fixes, better examples, and new tasks are very welcome, especially from people who've changed role or level themselves. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first: it explains the file format and the writing style.

## License

See [LICENSE.md](LICENSE.md).
