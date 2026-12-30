**Pages a human:** *Answer success rate below the SLO.* Condition: the fraction of questions that get an answer (not an error or timeout) burns through the error budget fast, for example over both a 5-minute and a 1-hour window. Why: customers are getting no answers right now, and it needs a person. Runbook first step: check the model provider's status and our fallback rate; if the primary provider is failing, confirm the fallback model is serving, or switch to the "a human will reply" mode.

**Dashboard only:** *Thumbs-down rate and handoff rate, daily.* Why: they move slowly and noisily, and nothing a sleepy engineer does at 3 a.m. would fix a quality drift. They're reviewed during working hours, and a sustained rise triggers the investigation from the previous task.

Principle: page on user-visible, urgent, actionable symptoms; trend everything else. See [SLOs](https://balaji1202.github.io/systemsengineering.info/slos.html).
