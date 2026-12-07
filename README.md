# AkôFlow Community Explorer

Operational queue for small, reproducible scientific workflows implemented and
published in the AkôFlow Community Explorer.

The repository is issue-first: research is captured in an issue before code is
written. The same issue then tracks implementation, daemon execution, validation,
Hub publication, and anonymous public verification.

## What belongs here

Each candidate issue must identify:

- the paper, authors, persistent identifier, code, data, and licenses;
- the exact result to reproduce (figure, table, map, curve, or metric);
- whether the scope is a full reproduction, a paper slice, or a method adaptation;
- the pinned inputs, parameters, versions, seeds, and expected CPU resources;
- an acceptance criterion and tolerance fixed before implementation;
- the scientific activities, their dependencies, parallel branches, aggregation,
  and expected artifacts;
- why the candidate adds a new scientific question or method to the catalog;
- provenance, redistribution constraints, limitations, risks, and open questions;
- a proposed README/gallery plan, including a result-bearing scientific figure,
  a result-bearing animation, and measured DAG and/or timeline evidence. An
  animation may be omitted only when the workflow has no honest evolving
  dimension; the scientific reason must be recorded in both the issue and README.

Prefer candidates with at least two independent scientific activities that can run
in parallel: ensembles, geographic tiles, parameter sweeps, independent
simulations, or method/scenario comparisons. Generating PNG and GIF files in
parallel does not by itself qualify a workflow as scientifically parallel.

## Issue states

- `research`: evidence is still being collected.
- `qualified`: inputs, licenses, novelty, DAG, and acceptance criteria are clear.
- `needs-data`: blocked on a usable or redistributable dataset.
- `needs-method`: the paper does not yet provide enough detail for reproduction.
- `duplicate`: better represented as a profile or version of an existing workflow.
- `ready-for-implementation`: reviewed and suitable for a separate implementation
  task.
- `implementing`: source, image, DAG, and validation are being built.
- `executing`: the reference scenario is running through the AkôFlow daemon.
- `publishing`: the validated reference run is being attached to a Hub version.
- `published`: the public page, gallery, imports, and result links were verified
  without an authenticated session.
- `blocked`: the next action requires external data, permission, credentials, or
  another state change; the issue must say exactly what is missing.

## Current implementation

| Issue | Workflow | Hub version | Latest run | State |
| --- | --- | --- | --- | --- |
| [#780 Gaussian filtering across tile seams](https://github.com/UFFeScience/akoflow-community-explorer/issues/780) | [tiled-gaussian-seams](https://github.com/UFFeScience/akoflow-examples/tree/main/computer-vision/tiled-gaussian-seams) | [v1](https://hub.akoflow.com/o/akoflow/community-explorer-issue-780-tiled-gaussian-seams?version=1) | `community-tiled-gaussian-hub-clean-metrics-2`, 513/513 activities completed | Contribution submitted; awaiting Hub review |
| [#62 Frogwatch occupancy](https://github.com/UFFeScience/akoflow-community-explorer/issues/62) | [frogwatch-occupancy-2002](https://github.com/UFFeScience/akoflow-examples/tree/main/ecology/frogwatch-occupancy-2002) | [v1](https://hub.akoflow.com/o/akoflow/community-explorer-issue-62-frogwatch-occupancy?version=1) | `community-frogwatch-occupancy-one-slot-v3`, 3/3 activities completed | Published; clean import and historical weight comparison pending |
| [#75 TSPLIB exact-tour audit](https://github.com/UFFeScience/akoflow-community-explorer/issues/75) | [tsplib-exact-tour](https://github.com/UFFeScience/akoflow-examples/tree/main/combinatorial-optimization/tsplib-exact-tour) | [v1](https://hub.akoflow.com/o/akoflow/community-explorer-issue-75-tsplib-exact-tour?version=1) | `community-tsplib-one-slot-v2`, 5/5 activities completed | Published; clean import pending |
| [#79 TNTP traffic equilibrium](https://github.com/UFFeScience/akoflow-community-explorer/issues/79) | [tntp-equilibrium](https://github.com/UFFeScience/akoflow-examples/tree/main/transportation/tntp-equilibrium) | [v1](https://hub.akoflow.com/o/akoflow/community-explorer-issue-79-tntp-equilibrium?version=1) | `community-tntp-one-slot-v3`, 4/4 activities completed | Diagnostic published; scientific criteria not met; centroid rule and objective units need correction |
| [#64 Matbench Steels prediction audit](https://github.com/UFFeScience/akoflow-community-explorer/issues/64) | [matbench-steels-audit](https://github.com/UFFeScience/akoflow-examples/tree/main/machine-learning/matbench-steels-audit) | [v1](https://hub.akoflow.com/o/akoflow/community-explorer-issue-64-matbench-steels-audit?version=1) | `community-matbench-steels-one-slot-v5`, 7/7 activities completed | Published; anonymous clean import pending |
| [#86 N-Queens exact search](https://github.com/UFFeScience/akoflow-community-explorer/issues/86) | N=14 exact-count workflow | [v1](https://hub.akoflow.com/o/akoflow/community-explorer-issue-86-nqueens-exact-count?version=1) | Original run and clean URI replay completed 1/1; N=14=365,596, N=4=2 | Partial publication; N=16/N=17 subtree campaign and result-bearing version pending |

The latest runs' per-activity summaries and CPU/memory samples are linked from
the example README. The Hub contribution status and exporter coverage are
recorded in [the 2026-12-07 report](reports/2026-12-07.md).

An issue is closed only after it has the `published` label and a final comment with
the public URL, run ID, workflow version, image digest, validation result, measured
parallel overlap, and artifact checksums. Failed or incomplete candidates remain
open with a precise blocker; duplicates may be closed after linking the canonical
workflow/version.

## Hourly worker

`automation/run-hourly.sh` starts one Codex worker in this workspace. The user-level
`akoflow-community-explorer.timer` runs hourly and never overlaps an active worker.
Each invocation reads the live GitHub issues, resumes the oldest actionable issue,
and leaves durable evidence in the issue and repository. See
`automation/worker-prompt.md` for the execution and publication gates.

The worker uses `main` as the continuous branch for both this queue repository and
the implementation repository. It fast-forwards before editing, commits validated
changes directly, and does not leave completed queue work in topic branches or
open pull requests.

## Propose a workflow

Open a **Scientific workflow candidate** issue and complete every applicable
section. Link primary sources whenever possible and clearly distinguish facts from
inferences or implementation ideas.
