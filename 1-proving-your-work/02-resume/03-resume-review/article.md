# Reviewing the resume

You wouldn't merge a large change without a review. A resume is a change to how people perceive you, and it improves fast with fresh eyes, because the one person who can't read it as a stranger would is you.

This article takes your first full draft, version 1, through three kinds of review, and turns the feedback into version 2.

## Three reviews, three questions

Each reviewer reads differently, and each can block you in a different way.

1. **An engineer who hires or interviews.** A senior colleague, or someone from your network who's on interview loops. Ask: *Do the claims sound real and relevant? What would you ask me first? What's missing?* They test credibility.
2. **A recruiter, or someone who screens resumes.** Ask: *What do you remember after thirty seconds? Would this pass a first filter for the role I'm targeting? Is anything confusing?* They test clarity and fit. If you don't know one, ask your network for an introduction; a recruiter who's asked by someone they know will often do a quick read.
3. **You, a day later, with a checklist.** The next section has it. A day's distance makes it possible to see what you wrote instead of what you meant.

Ask for the review in a way that's easy to say yes to: a specific question, a deadline a few days out, and a PDF attached. "Could you spend ten minutes on my resume and tell me what you'd ask first in an interview?" gets better feedback than "Any thoughts?"

```smart header="The thirty-second read"
Ask one reviewer to read for thirty seconds, put it face down, and tell you what they remember. Whatever they remember is what your resume says. If it's your current title and not "built a crash-safe scheduler", the top third needs work.
```

## The self-review checklist

Leave the draft for a day, then check it line by line:

- **The top third** names the role you're targeting, with evidence: the summary and the first section after it.
- **Every bullet** has a verb, a how, and a result; none starts with "Responsible for".
- **Numbers** are present, plausible, defensible, and have their conditions in your notes.
- **No exaggeration.** You can talk about every line for two minutes.
- **Keywords** from target job descriptions appear where they're true.
- **Layout:** one column, consistent dates and tense, a PDF with selectable text (see [resume anatomy](info:resume-anatomy)).
- **Proofread aloud.** No spelling errors; consistent capitalization of technologies (PostgreSQL, Kubernetes, TypeScript).
- **Links work** and lead to polished repositories (the next section, [the portfolio](info:portfolio), covers polishing them).
- **Length:** one page unless you have strong reasons.

## Handling feedback

Feedback on a resume is feedback on how you present yourself, and it's easy to take personally. Treat it like a code review:

- **Collect, don't argue.** Write down each reaction first. Decide later. You can't un-hear defensiveness, and a reviewer who meets it stops giving feedback.
- **Look for patterns.** If two reviewers trip on the same line, it's confusing, whatever you meant.
- **Separate taste from signal.** Fonts, section order, and whether to have a summary are taste: reviewers disagree, and any reasonable choice is fine. "I didn't understand what you did here" is signal. So is "I wouldn't believe this number."
- **Version it.** Save `resume-v1.pdf`, `resume-v2.pdf`, and a short changelog of what changed and why. When a later reviewer says the opposite, you'll remember why you chose what you did.

Here's a changelog entry from Asha, the frontend engineer moving to backend from [resume anatomy](info:resume-anatomy):

```text
v2 (2026-11-18)
- Summary: lead with the scheduler, not "6 years of frontend". Both reviewers
  remembered "frontend" first.
- Raft bullet: added "seeded bugs"; engineer reviewer asked "how do you know
  your tests work?"
- Removed "Terraform" from skills: couldn't answer the recruiter's question
  about it.
- Kept the two-line summary despite one reviewer preferring none (taste).
```

## Variants

Keep the **master** with everything, and make **targeted** versions from it for each kind of role. Asha's, for example:

- **Backend or platform:** lead with the scheduler and the ledger; operations bullets high.
- **Full-stack with systems depth:** keep two strong frontend bullets near the top; lead the summary with "end to end".
- **AI product team:** lead with the returns agent and triage evals; the scheduler shows you can build the reliable backend under them.
- **Infrastructure or SRE-leaning:** observability, Kubernetes, incident, and load-test bullets first.

A variant reorders, retitles the summary, and swaps two or three bullets. It never adds anything that isn't in the master. Emphasize; don't misrepresent.

## Cover letters and short notes

Many roles don't ask for a cover letter. When one is requested, or when you write directly to a hiring manager, keep it to 120 to 180 words, in three parts. Asha's note below shows them:

1. **Why this role and company**, specifically. Name the team, the product, or a talk or post of theirs that connects to your work.
2. **What you bring**: two proof points, with numbers.
3. **The ask**: a short conversation, or consideration for the role.

```text
Hi Priya,

I read your team's post on moving order processing to an outbox, and it's
close to work I've been doing: I replaced a dual write with a transactional
outbox in a side project and injected [200] relay crashes without losing an
event.

I'm a senior frontend engineer at Shopwell moving into backend systems. Two
things I'd bring: I built a job scheduler in Java and PostgreSQL that
survives killed and frozen workers (load and failure tests are in the repo),
and at work I traced our slowest API to an N+1 pattern and shipped the fix
behind a flag, cutting p95 by [80] percent.

I've applied for the Backend Engineer role on your team. If it's useful,
I'd be glad to walk you through the scheduler in 20 minutes.

Asha
github.com/asharao/scheduler
```

That's about 120 words, with no generic enthusiasm and two links' worth of proof. Reaching out like this is covered fully in [getting conversations](info:getting-conversations).

## Summary

- Get three reviews: an engineer for credibility, a recruiter for clarity and fit, and yourself a day later with the checklist.
- Ask specific questions; the thirty-second read shows what your resume really says.
- Collect feedback without arguing, look for patterns, and separate taste from signal.
- Version the resume and keep a changelog.
- Make targeted variants from the master by reordering and re-emphasizing, never by adding.
- Cover letters and notes: 120 to 180 words, specific, two proof points, one ask.
