# Targeting: roles, levels and companies

Applying to every posting that matches a keyword wastes effort. Choosing matters even more when you're changing role or level. Some teams will happily hire a strong engineer whose depth in the new area is recent and shown through projects; others insist on years of the exact title. Aim your effort at the first kind.

This article helps you choose which roles to aim at, at which level, and at which companies, and then match your evidence to each one. The result is a target list that feeds [the pipeline](info:pipeline).

## What the titles mean, roughly

Titles in this area aren't standardized. The same title can mean very different work at two companies, so treat this list as a starting vocabulary, not a definition:

- **Applied AI engineer, AI engineer, LLM engineer:** builds product features on top of models: prompts, retrieval, tool use, agents, evals, and the services around them. This is the closest match to the work in [aiengineering.info](https://balaji1202.github.io/aiengineering.info/).
- **Full-stack engineer (AI product):** owns a feature from the UI to the database, where the feature happens to involve a model. Suits engineers who have shipped user-facing features as well as services.
- **AI platform or ML platform engineer:** builds the shared layer other teams use: an LLM gateway, eval infrastructure, retrieval services, cost and usage tracking. Values the systems depth from [systemsengineering.info](https://balaji1202.github.io/systemsengineering.info/).
- **Backend or platform engineer:** services, APIs, data stores, deployment. Still a good target; many of these teams now run AI features.
- **Forward-deployed or solutions engineer:** builds AI integrations with or for customers. Mixes engineering, communication and travel.
- **Machine learning engineer, research engineer:** usually means training, fine-tuning and evaluating models themselves, with Python, PyTorch and GPUs. That is a different path from this one. Some companies use "ML engineer" for applied work, so read the description before deciding.

```warn header="Read the responsibilities, not the title"
An "AI engineer" posting that asks for distributed training, CUDA kernels and published research is a research role. A "backend engineer" posting that mentions retrieval pipelines, evals and agent tooling may be exactly the job you want. The title tells you very little; the responsibilities and requirements tell you nearly everything.
```

## Reading a job description

Split every requirement into one of four buckets:

- **Must-haves:** "built and operated production services", "strong SQL", "experience evaluating LLM output". Check each one against your evidence.
- **Nice-to-haves:** a specific vector database, a specific cloud, a specific framework. Don't rule yourself out over these; tools are learnable and interviewers know it.
- **Signals about the work:** "on-call rotation", "greenfield", "migrating from a prototype", "customers in regulated industries". What will the job really be like day to day?
- **Red flags:** a vague scope, an impossible list (ten years of experience with tools that are three years old), "rockstar" or "ninja", no mention of engineering practices.

For AI roles, a few phrases tell you a lot:

| Phrase | What it suggests |
|---|---|
| "evals", "quality metrics", "regression testing for prompts" | The team measures quality. A good sign, and a topic you can speak to. |
| "in production", "real users", "on-call" | There's a shipped product, not only demos. |
| "fine-tuning", "pre-training", "PyTorch", "GPU clusters" | Model-building work. Probably not your target. |
| "prompt engineer" as the whole role | Often a narrow role with little engineering ownership. Ask what else it involves. |
| "AI" in every sentence, but no product described | The company may not know yet what it wants to build. Ask. |

A rule of thumb many career changers find useful: if you can show evidence for most of the must-haves, roughly two thirds or more, and can explain the rest honestly, apply. People switching specialties tend to under-apply because of unmatched nice-to-haves.

## Levels

Companies use level ladders (names like L4/L5, Senior/Staff, or IC3/IC4) that describe expectations rather than years:

- **Scope:** a feature, a service, a system spanning several teams.
- **Ambiguity:** whether you're handed a defined problem or expected to find and frame it.
- **Leverage:** design reviews, mentoring, raising the bar for others.
- **Impact:** what changed because of your work, and how it was measured.

When you change specialty there are two common choices:

- **Same level:** at companies that value transferable skills, where your seniority in ownership, communication and product sense carries over. Typical for full-stack and AI product roles.
- **One level lower in the new specialty:** where the role needs deep specialist experience you don't have yet, with a plan to move up quickly.

Neither is wrong. Decide your tolerance on purpose, write it down, and weigh title, learning and pay against each other. [Negotiation](info:negotiation) covers negotiating level with evidence when an offer arrives.

## Choosing companies

Weigh each company on criteria you choose before you see their logo:

- **Engineering culture:** code review, tests, healthy on-call, blameless postmortems. Look at their engineering blog, talks and open-source repositories.
- **AI maturity:** is there an AI feature in production with real users? Do they evaluate it? A team that ships and measures will teach you far more than one that demos.
- **Learning:** who would you learn from?
- **Product and domain:** do you care about what they build?
- **Stage and stability:** a startup with a year of runway is a different bet from a public company.
- **Location and remote policy.**
- **Compensation and equity:** research it (below) and ask directly.
- **Manager quality:** the strongest predictor of your day-to-day experience. Ask to meet your future manager before you accept ([Team due diligence](info:team-due-diligence)).

Then sort the list into three tiers:

- **Tier A (5 to 10 companies):** roles you'd be thrilled to get. These get the most research and preparation.
- **Tier B (10 to 20):** good fits. Apply steadily.
- **Tier C (a few):** roles you'd consider, where interviews are lower stakes. You'll schedule these first, as practice ([The pipeline](info:pipeline)).

## Research each Tier A company

For each Tier A company, spend an hour on their product, stack, engineering posts, public incident reports, open-source code, financial health (public information only), and the people on the team. Employee review sites are one-sided; treat them as hints.

Write down **two specific reasons** you want to work there and **two specific contributions** you could make. "I like your mission" is not specific. "Your post on grading support answers with a rubric is how I built the eval for my returns agent, and I'd like to work on that problem at your scale" is.

## Matching your evidence

For each Tier A role, map the must-haves to your evidence, with links. Your [evidence file](info:evidence-file) and [defensible claims](info:defensible-claims) are the raw material. Here's Theo's map, a mobile engineer aiming at an applied AI role:

| Must-have | My evidence | Gap? |
|---|---|---|
| Production backend services | Job service with leases and fencing, load-tested ([write-up link]) | Not at work yet |
| LLM evaluation | Eval suite for the returns agent, run in CI, graders with a rubric | |
| Retrieval | RAG support bot with reranking, measured on a labeled set | |
| On-call experience | On-call for the mobile app's releases for two years | Backend on-call |

Use the map to tailor the top of your resume ([Resume anatomy](info:resume-anatomy)) and the first lines of your outreach ([Getting conversations](info:getting-conversations)).

For each real gap, prepare an honest answer: what you don't have, what you've done that's closest, and how you'd close it. For example: "I haven't run a vector database at production scale. I built retrieval with Postgres and pgvector, measured recall on a labeled set, and know which numbers I'd watch as it grew. Here's how I ramped up on Kubernetes last year in a similar situation."

## Compensation research

You'll need a range for each level before the first recruiter asks. Gather **current, region-specific** data from several sources: salary-sharing sites, peers, recruiters, and pay ranges in job postings where local law requires them. Triangulate into a range rather than trusting one number. Learn the parts of total compensation (base, bonus, equity and its vesting, benefits); [Offer anatomy](info:offer-anatomy) explains them.

## What goes wrong

- **One generic resume sent to hundreds of roles.**
- **Ruling yourself out** over nice-to-haves.
- **Targeting only famous companies,** where the competition is heaviest and the AI work may be far from your team.
- **Confusing model-training roles with applied roles,** and preparing for the wrong interviews.
- **Skipping team research,** then asking generic questions in the interview.
- **Ignoring manager quality.**
- **Accepting a title that blocks your goal** without a plan to get past it.

## Summary

- AI titles aren't standardized: read responsibilities and requirements, and separate applied AI work from model-training work.
- Sort requirements into must-haves, nice-to-haves, signals and red flags; apply when you can evidence most must-haves and explain the rest.
- Decide your level tolerance on purpose: same level where skills transfer, one lower where deep specialism is required.
- Choose companies on criteria you set in advance, including whether their AI features are in production and measured.
- Build a three-tier list, research Tier A deeply, and map each must-have to evidence and each gap to an honest answer.
- Research compensation as a range from several current sources.
