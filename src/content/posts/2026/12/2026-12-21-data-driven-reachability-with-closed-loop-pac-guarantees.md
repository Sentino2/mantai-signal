---
title: "Data-Driven Reachability with Closed-Loop PAC Guarantees"
date: 2026-12-21T16:50:17+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.35190v1"
ext_id: "arxiv:2612.35190v1"
tags: ["hardware"]
summary: "This paper addresses the computation of forward reachable sets for discrete-time stochastic dynamical systems with unknown nonlinear dynamics and additive disturbances. While data-driven methods often use sampling techniques to derive probably approximately correct (PAC) guarantees, they typically assume identical design-time and deployment-time distributions. However, any feedback controller indu"
---

This paper addresses the computation of forward reachable sets for discrete-time stochastic dynamical systems with unknown nonlinear dynamics and additive disturbances. While data-driven methods often use sampling techniques to derive probably approximately correct (PAC) guarantees, they typically assume identical design-time and deployment-time distributions. However, any feedback controller induces a distribution over visited states that generally differs from the open-loop distribution. This distribution shift can invalidate standard correctness guarantees, presenting a major limitation in data-driven controller synthesis. We propose a novel framework that leverages the smoothing induced by additive disturbances with bounded densities to derive closed-loop PAC guarantees. Crucially, our guarantees hold simultaneously for all admissible feedback controllers, thereby enabling synthesis. To demonstrate the effectiveness of our approach, we synthesize controllers with closed-loop PAC guarantees for nonlinear stochastic systems without requiring Lipschitz continuity of the dynamics or closed-loop trajectories.

[Read the original at arXiv →](https://arxiv.org/abs/2612.35190v1)
