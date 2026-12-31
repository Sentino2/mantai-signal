---
title: "EvolveHLS: Evolving HLS Algorithms with LLMs Across Design Families"
date: 2026-12-30T17:14:02+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.48893v1"
ext_id: "arxiv:2612.48893v1"
tags: ["models"]
summary: "A high-level synthesis (HLS) compiler performs allocation, scheduling, and binding with fixed, human-written heuristics. Hyperparameter tuning adjusts the exposed parameters of these heuristics for each design. However, the heuristic code stays one-size-fits-all and limits the achievable quality of results (QoR). This paper presents EvolveHLS, to our knowledge the first framework for repository-sc"
---

A high-level synthesis (HLS) compiler performs allocation, scheduling, and binding with fixed, human-written heuristics. Hyperparameter tuning adjusts the exposed parameters of these heuristics for each design. However, the heuristic code stays one-size-fits-all and limits the achievable quality of results (QoR). This paper presents EvolveHLS, to our knowledge the first framework for repository-scale evolution of the heuristics of an HLS compiler. EvolveHLS uses an agentic flow with Monte Carlo Tree Search to evolve the heuristic code and tune hyperparameters of the open-source compiler PandA-Bambu, stage by stage. Each design then requires its own evolution, which incurs a large token and compute cost. EvolveHLS therefore introduces a methodology to transfer evolved algorithms across designs, with a one-time offline step to build design families. It evolves one design of each family and applies the evolved algorithm to all designs of the family. An unseen design is only classified into a family from a single run of the original compiler, with no tuning, no evolution, and no tokens. Across 30 PolyBench benchmarks, design-specific EvolveHLS reduces the mean weighted latency-area cost by 45.1% compared to the original compiler, in 39.3 hours per design. At an equal runtime of 11.4 hours, the reduction is 10.8% compared to OpenTuner hyperparameter tuning. On unseen designs, family-specific EvolveHLS reduces the mean cost by 29.9% compared to the original compiler, in 23.3 minutes per design. This is 101x faster than design-specific evolution and about 30x faster than OpenTuner. With the best of all four family representatives, it is about 12x faster than OpenTuner and has a lower mean cost.

[Read the original at arXiv →](https://arxiv.org/abs/2612.48893v1)
