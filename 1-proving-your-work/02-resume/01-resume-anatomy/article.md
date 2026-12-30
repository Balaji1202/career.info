# Resume anatomy

A resume has one job: get a skim-reader to take the next step. It works the way a good landing page does: a clear headline, a scannable structure, proof near the top, and nothing that doesn't earn its place.

This article covers the structure of a resume written by someone changing role or level. [The next article](info:resume-bullets) covers the bullets, which are most of the content.

## The structure

Keep it to one page if you have less than about ten years of experience, and two pages at most otherwise. From top to bottom:

1. **Header.** Name, location (city and country, plus time zone or "open to remote" if relevant), email, and links: GitHub, portfolio site, LinkedIn. Leave out a photo and personal details unless local norms expect them.
2. **Summary.** Two or three lines: who you are and what you offer, in plain words.
3. **Skills.** Grouped, honest, and ordered by strength.
4. **Selected projects.** Three or four entries with two to four bullets each.
5. **Experience.** Reverse-chronological, with bullets that bring work relevant to the target role forward.
6. **Education and certifications.** Brief.
7. **Optional:** writing, talks, open-source contributions.

Here's the skeleton, one page, for Asha, a senior frontend engineer at an online store who is moving into backend and AI systems:

```text
ASHA RAO
Lisbon, Portugal (UTC+0) · open to remote in Europe
asha@example.com · github.com/asharao · asharao.dev · linkedin.com/in/asharao

SUMMARY
Senior engineer moving from frontend to backend and AI systems. Built and
load-tested a crash-safe job scheduler (Java, PostgreSQL), a Raft key-value
store with fault-injection tests, and an LLM returns agent with evals in CI.
Strong on end-to-end performance and reliability.

SKILLS
Languages   Java, TypeScript, SQL
Data        PostgreSQL, Redis, Kafka
AI          Claude API, tool calling, retrieval, evals
Infra       Docker, Kubernetes, GitHub Actions, Terraform (basic)
Practices   load testing, profiling, observability, incident response

SELECTED PROJECTS
Durable task scheduler · github.com/asharao/scheduler          2026
  - (two to four bullets)
Raft key-value store · github.com/asharao/raft-kv               2026
  - ...
Returns agent · github.com/asharao/returns-agent                2026
  - ...

EXPERIENCE
Senior Frontend Engineer, Shopwell                       2022 - present
  - (three to five bullets, backend-relevant work first)
Frontend Engineer, Brightline Media                        2019 - 2022
  - ...

EDUCATION
B.Sc. Computer Science, University of Porto                        2019

WRITING
"What my chaos test missed" · asharao.dev/raft-chaos                 2026
```

The names and details are invented; the shape is what to copy.

### The summary

The summary is the only part many readers finish, so it has to say what you are now, not what you were. Compare two of Asha's:

- "Passionate frontend developer with 6 years of experience looking for new challenges in backend."
- "Senior engineer moving from frontend to backend and AI systems. Built and load-tested a crash-safe job scheduler (Java, PostgreSQL), a Raft key-value store with fault-injection tests, and an LLM returns agent with evals in CI."

The first describes a wish. The second describes evidence, and names the technologies a reader is scanning for. It also states the career change openly, which is better than hiding it: the reader will notice anyway, and you'd rather they noticed it in a sentence you wrote.

Write a summary for each kind of target. For Asha that's an internal move, an external backend role, a platform or infrastructure role, and an AI product team. They differ in which two or three proof points come first.

### Skills

List only what you can discuss in depth. A skills section as long as the page tells the reader you'll list anything you touched once, and makes them doubt the rest.

Group skills, and put the strongest first in each group. If something is basic, it's fine to say so ("Terraform (basic)"); it's better than being found out.

### Projects above experience

For most resumes, experience comes before projects. When you're changing direction, it's often the other way around. Your most relevant evidence is in the projects, and a skim-reader looks at the top half. Put them first, at least until you have work in the target area at your job to lead with.

Once you've shipped that kind of work at your current job, that changes. A fix you shipped to real users is stronger than any side project, so it goes in the experience section and that section can move up.

## Translating your current experience

Your current experience stays on the page. The trick is to bring forward the parts that transfer to the target role. Here's how Asha does it for a move from frontend to backend:

| You did | Bring forward |
|---|---|
| Led a migration | Scope, risk handling, the rollout (flags, canaries), the measured effect |
| Improved page load | End to end: payload sizes, caching headers, API round trips, p75 on mobile |
| Built a real-time feature | The protocol, reconnection, backpressure, ordering |
| Owned the design system | API design, versioning, deprecation, adoption across teams |
| Mentored engineers | Leverage |

The same exercise works for any move. Noor, a QA engineer moving to backend, brings forward the test infrastructure she built and the production failures it caught. Someone going for a staff role brings forward the work that crossed team boundaries.

The story you want the reader to take away: the new role isn't a fresh start for this person, it's the next step of someone who already owned real work.

## Language and style

- **Plain, specific, active.** Avoid "responsible for", "helped with", "various", "cutting-edge", and "passionate".
- **Numbers with units**, used consistently. Spell out an acronym the first time unless every reader knows it.
- **Past tense** for finished work, present tense for your current role.
- **One idea per bullet**, under two lines.
- **Order bullets by relevance** to the target role, not by date.
- **Consistent names**: PostgreSQL, Kubernetes, TypeScript, not a mix of spellings.
- **Nothing beyond your evidence.** Every line is something an interviewer may ask about.

Keep one **master resume** with everything, in `career/resume.md`. For each application, copy it, reorder, re-emphasize, and cut to a page. Never add something to a tailored version that isn't in the master.

## Format and applicant tracking systems

Many companies run applications through an applicant tracking system (ATS) that extracts the text before a person sees it. A layout that looks fine to you can come out scrambled. To stay safe:

- Use a clean, single-column layout and a common font.
- Use standard section names: Summary, Skills, Projects, Experience, Education.
- Don't put important text in images, tables, text boxes, headers, or footers.
- Export a PDF with selectable text, or a `.docx` if they ask for one.
- Use words from the job description **where they're true**: the technologies and practices you actually have.
- Name the file `Firstname-Lastname-Resume.pdf`.

Then check what a machine sees. On macOS or Linux, with poppler installed:

```bash
pdftotext -layout Asha-Rao-Resume.pdf -
```

If the output has sections in the wrong order, bullets glued together, or missing text, a parser will have the same trouble. Pasting the PDF's text into a plain editor is a quick substitute.

```smart header="Two-column templates"
Many attractive resume templates use two columns: skills on the left, experience on the right. Text extraction often reads straight across both columns, interleaving lines. If you love a two-column design, check it with `pdftotext` first; usually it's safer to give it up.
```

## Common mistakes

- **A skills list as long as the page.**
- **Duties instead of results.** "Responsible for the checkout API" says what your job was, not what you did.
- **Project bullets that describe the tutorial** rather than what you added, tested, or decided.
- **Inflated titles or invented numbers.** These end processes at the interview or reference stage, and they're the hardest mistake to recover from.
- **Typos.** Read it aloud, and have two people proofread it.
- **A story only you can decode.** Internal project names, team acronyms, and jargon from your current company mean nothing to the reader.

```warn header="Don't hide the change"
It's tempting to retitle your current role to sound like the one you want, as Asha could by turning "Senior Frontend Engineer" into "Software Engineer", and hope nobody notices. Use your real title. A reader who discovers the change in the reference check wonders what else you smoothed over; a reader who sees it stated plainly, with evidence next to it, sees a deliberate move.
```

## Summary

- Header, summary, skills, projects, experience, education: one page under about ten years of experience.
- The summary says what you are now, with two or three proof points and the technologies a reader scans for.
- List only skills you can discuss in depth, grouped and ordered by strength.
- When you're changing direction, projects often go above experience until you've shipped work in the target area at your job.
- Keep your current experience, reframed around what transfers to the target role.
- Single column, standard headings, selectable text; check with `pdftotext`.
- Keep a master resume and tailor copies; never add what isn't in the master.
