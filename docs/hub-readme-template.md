# AkôHub README model

Use the [Montage 050 showcase](https://hub.akoflow.com/o/akoflow/scientific-workflows-montage-050) as the reference for Community Explorer publications. The README on the AkôHub publication is the primary explanation. Also keep the source example README in the examples repository.

1. **Overview.** Say what the workflow computes, why it matters, and what the reader can see or download.
2. **Provenance and credits.** Name the original authors and teams, cite the title and year of the source article with a DOI or public link, link the upstream project and data, and describe what was adapted. Record data and software terms when available.
3. **Workflow.** Explain the stages, their dependencies, what runs concurrently, and how intermediate products move between activities.
4. **Run and import.** Give the exact versioned Hub URI, Desktop import steps, execution profile, prerequisites, and links to the source and environment configuration.
5. **Inputs and outputs.** Identify the data selection, executable version or digest, and what each final artifact represents.
6. **Measured results.** Record the actual run ID, completed activities, runtime, observed parallelism, available metrics, and scope limitations. Label configuration or historical results separately.
7. **Images and walkthrough.** Embed actual result images or GIFs inside the Hub README, with captions explaining each. Include several distinct views where the run produces useful ones, such as a final image, a diagnostic map and an execution timeline. Use public URLs and verify they render on the publication without signing in. Identify illustrative figures that are separate from the measured run.

## Authors, references, and licenses

Use this section heading in the Hub README. For each relevant paper, use a complete citation when the information is available: author list or first author and “et al.”, article title, journal or proceedings, volume and year, pages or article number, and a clickable DOI or public source URL. Identify what the paper contributed to this workflow.

Credit the original workflow, software, datasets and model outputs separately when they have different authors or owners. Name the applicable licenses and link to the original terms. Preserve any required upstream license text, attribution and disclaimers with the prepared inputs and derived artifacts as the terms specify. Do not assume one license covers the source code, observations and model outputs.

Example: Rasp et al., “WeatherBench 2: A Benchmark for the Next Generation of Data-Driven Global Weather Models,” *Journal of Advances in Modeling Earth Systems* 16 (2024), e2023MS004019. [DOI: 10.1029/2023MS004019](https://doi.org/10.1029/2023MS004019). Credit GraphCast forecasts separately to Lam et al. (2023) and retain the relevant Google, ECMWF and Copernicus notices for the inputs and derived products as required by their terms.

## Publishing cadence

One successful run with real or explicitly labeled synthetic inputs is enough to publish the implemented workflow. Include the available activity metrics, resource series, and outputs, then record the delivered scope and move to the next issue. When readers need to recognize the input data, show a representative image before the results. Prefer an animated GIF when time or movement is part of the result.

Choose the activity count based on real workflow stages and independent units of work. Prefer smaller examples early in the queue. Workflows with 10–30 activities are welcome, and 100–200 are reasonable when the data or method naturally calls for that many tasks. Keep host concurrency within the available CPU and memory, independently of the total activity count.

For Community Explorer runs on the installed Docker daemon, use the
`community-docker-4slots` environment with `community-docker-4slots-scope`
and `community-docker-4slots-topology` by default. It advertises four
scheduling slots, each with one logical CPU and a 512 MiB memory budget.
Set worker libraries to one thread and keep a single workflow and image build
in flight. Use CPU and memory series to size the next workload. If activities
need more RAM, use a smaller recut or a lower-concurrency plan with larger
per-task budgets. Check available memory before raising concurrency. Four
1 GiB resident tasks would leave no headroom on this host. The planning
budget is not evidence of a Docker-enforced memory limit.
