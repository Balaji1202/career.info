# Online presence

A landing page's metadata, its title, description, and preview image, decides whether anyone clicks. Your online profiles are the metadata of your career: they're what appears when someone searches your name or opens a link you sent.

This article sets up the places people look, and then ships everything you've prepared in Part 1: the article, the portfolio, and the profile updates.

## What people see

A typical path for a hiring manager or a recruiter goes like this: they read your application or message, search your name, open your LinkedIn profile, and click through to your GitHub or portfolio site if there's a link. In a few minutes they've formed a view. Prepare each stop on that path, and make them agree with each other.

## GitHub

- **A profile README.** GitHub shows the README of the special repository named after your username (`asharao/asharao`) at the top of your profile. Two or three lines on who you are and what you focus on, then links to your three portfolio projects and your best article.
- **Pinned repositories.** The three from [the portfolio](info:portfolio), each with a clear one-line description and topics.
- **Clean up.** Archive stale experiments; make private anything embarrassing or confidential; check there are no secrets anywhere in public history.
- **The contribution graph isn't the point.** Nobody serious judges you by green squares. The pinned work is what they read.

A profile README can be this short. Here's the one Asha, the frontend engineer moving to backend from [resume anatomy](info:resume-anatomy), wrote:

```markdown
Engineer moving from frontend to backend and AI systems. I build services
that stay correct when things fail, and measure them.

- [scheduler](https://github.com/asharao/scheduler): a job scheduler that never loses or duplicates work, even when workers are killed
- [raft-kv](https://github.com/asharao/raft-kv): a Raft key-value store, tested with fault injection
- [returns-agent](https://github.com/asharao/returns-agent): an LLM agent that issues refunds safely, evaluated in CI

Writing: [How a frozen worker can corrupt your jobs](https://asharao.dev/fencing)
```

### Open-source contributions

A few small, thoughtful contributions to tools you actually use show that you can work in someone else's codebase: a documentation fix, a bug report with a minimal reproduction, a small feature the maintainers asked for. Choose projects with active maintainers, read their contribution guide first, and never send drive-by pull requests just to have them. Quality and fit matter far more than count.

## LinkedIn

LinkedIn is the default professional profile in many countries; where another site plays that role, the same advice applies.

- **Headline.** Specific, not "Looking for opportunities". Asha's reads "Software engineer, frontend to backend and AI systems: reliability, performance, distributed systems (Java, PostgreSQL)." It's what appears in search results, so it's what makes you findable.
- **About.** Four to six short lines: what you work on, what you're strongest at, one proof point, what you're looking for, and how to reach you.
- **Experience.** Mirror your resume bullets, with relative numbers for anything confidential. A reader who compares the two should find the same story.
- **Featured.** Link the flagship repository and your article.
- **Skills.** Only ones you can defend. A few endorsements from people who saw the work are worth more than many from people who didn't.
- **Activity.** A modest rhythm is enough: share your article, and comment thoughtfully on posts in your area now and then. Don't post platitudes.

```warn header="Searching while employed"
If you're searching quietly, don't announce it publicly. LinkedIn has a setting that signals you're open to work only to recruiters, and it says it tries to hide that signal from recruiters at your own company, but that can't be guaranteed. Assume your employer could find out, and be ready for that conversation before you turn it on. If your internal route is still open, have that conversation first.
```

## A personal site

Optional, but valuable: the site is itself a small sample of your work. One page is enough:

- your name and a one-paragraph bio,
- your three projects, each with its pitch, a diagram, and links,
- your articles,
- your resume as a PDF, and contact details.

Keep it static, fast, and accessible: semantic HTML, good contrast, alt text, and fast on a phone. Avoid heavy animation; it gets in the way of the content.

## Talks

A ten-minute internal talk, a lightning talk at a meetup, or a recorded screencast of your demo builds credibility and starts conversations. Turn one of your articles into a talk; the structure transfers directly. Record yourself practicing once; it's uncomfortable and very effective.

## Privacy and professionalism

- **Search your own name** in a private browser window and read what comes up. Fix what you can, and ask for removal of anything you can't fix that conflicts with your goals.
- **Use the same name and photo** everywhere, so people know they've found the right person.
- **Be careful with opinions about employers and colleagues.** Assume future colleagues will read everything.
- **Never post confidential information:** internal metrics, customer data, unreleased plans.

## Ship it

Everything in Part 1 is now ready, or close. Shipping beats polishing: after this, you have something real to point to in every conversation. Run through a pre-flight check:

**The article**

- Every number verified against your scripts; commands to reproduce included.
- A limitations section.
- No confidential data; licenses and attributions correct.
- Read by someone else; links tested; code blocks render.

**The repositories**

- README with quick start and evidence table; a fresh-clone run verified.
- Secret scan clean; license added.

**Profiles and site**

- GitHub profile README and pins updated.
- LinkedIn headline, About, and Featured updated.
- Site deployed, fast on a phone, accessible; resume PDF linked.

Then publish, and share it with a short message that has substance: the problem, the surprising finding, and the link.

```text
I built a Raft key-value store and tried to break it. Random crashes
found the obvious bugs in seconds; two subtle ones survived [nine] runs
each. Here's what that taught me about testing distributed systems:
https://asharao.dev/raft-chaos
```

Send it personally to three people who'd find it useful, as a gift rather than a request, including one at a company you admire. Respond to comments within a day or so, and correct mistakes visibly.

Finally, reuse it: add it to your resume under Writing, link it from the repository README, and turn it into a short talk.

## What goes wrong

- **A headline that says nothing**, like "Passionate engineer".
- **An empty GitHub, or one with forty forks and nothing original.**
- **Inconsistencies** between the resume, LinkedIn, and what you say in interviews.
- **Self-promotion without substance.**
- **Endless polishing.** Set a date and ship.
- **Silence after publishing.** One message to a few relevant people isn't spam; it's how work gets read.

## Summary

- People search your name, open LinkedIn, and click through to GitHub or your site. Prepare each stop, and make them consistent.
- GitHub: a short profile README, three pinned projects, a clean history; contributions only where they're genuine.
- LinkedIn: a specific headline, a short About with one proof point, bullets that mirror your resume.
- A one-page personal site is optional, and a small sample of your work in itself.
- Be discreet about searching while employed; search your own name; never post confidential information.
- Ship the article, repositories, and profiles; share with substance; reuse the article everywhere.
