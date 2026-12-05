---
title: "Rare Chance-Constrained Freeway Traffic Control via Large Deviation Approximations"
date: 2026-12-03T15:55:22+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.05969v1"
ext_id: "arxiv:2612.05969v1"
tags: ["hardware"]
summary: "We develop a rare chance-constrained optimal control framework for freeway traffic modeled by a second-order partial differential equation coupled with a ramp queue. The framework maximizes traffic efficiency under uncertain mainline inflow and ramp demand, while joint or individual chance constraints limit the probabilities of excessive mainline density, ramp queue spillover, and large speed diff"
---

We develop a rare chance-constrained optimal control framework for freeway traffic modeled by a second-order partial differential equation coupled with a ramp queue. The framework maximizes traffic efficiency under uncertain mainline inflow and ramp demand, while joint or individual chance constraints limit the probabilities of excessive mainline density, ramp queue spillover, and large speed differences. To enforce them without sampling, we approximate these probabilities by large deviation theory with first- and second-order reliability methods (FORM and SORM). These approximations convert the chance-constrained problem into a tractable deterministic nonlinear optimization problem, whose size is independent of the risk threshold. We establish sufficient conditions under which its solution is feasible for the original problem. Experiments cover ramp metering in human-driven traffic and its combination with autonomous vehicle velocity control in mixed traffic. In human-driven traffic, our method satisfies the chance constraint for risk thresholds of 0.5% and 5% on every seed without weight tuning, unlike conditional value-at-risk (CVaR) and scenario-based min-max control. In mixed traffic, it has higher throughput and smaller ramp delay than CVaR and feedback ramp metering.

[Read the original at arXiv →](https://arxiv.org/abs/2612.05969v1)
