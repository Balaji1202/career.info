> ## Limitations
>
> - **One machine.** The load generator, the API, the workers, and PostgreSQL all ran on the same laptop ([8] cores, [16] GB). They compete for CPU, so absolute numbers would differ on separate machines. The *difference* between the two load models is the point, and it appeared in every run.
> - **Short runs.** Each run lasted [120] seconds after a [30]-second warm-up. Longer runs might show effects like table bloat or garbage-collection patterns that these didn't.
> - **Few repetitions.** I ran each configuration [5] times. The p99 spread between runs was about [±12] percent; the gap between closed and open loop was several times larger than that.
> - **One workload.** Submissions only, with small payloads. A mixed read and write workload could behave differently.
> - **Two tools.** The closed-loop numbers come from [tool A], the open-loop ones from [tool B] at a fixed arrival rate. I read how each one says it computes percentiles, but I didn't audit their code.

A good limitations section does three things: it names the doubt before the reader raises it, it says why the main conclusion survives the doubt (or admits that it might not), and it's specific. "Results may vary" is not a limitation; "the load generator shared a CPU with the system under test" is.
