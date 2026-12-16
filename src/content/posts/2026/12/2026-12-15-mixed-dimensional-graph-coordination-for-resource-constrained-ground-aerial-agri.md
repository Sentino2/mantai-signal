---
title: "Mixed-Dimensional Graph Coordination for Resource-Constrained Ground-Aerial Agricultural Teams"
date: 2026-12-15T17:50:48+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.24982v1"
ext_id: "arxiv:2612.24982v1"
tags: ["hardware", "models", "traction"]
summary: "This paper presents a mixed-dimensional graph-based mission coordination framework for heterogeneous ground-aerial robot teams which performing energy- and payload-constrained agricultural field operations. First, The workspace is represented as a labeled metric graph and connector route nodes in a common planning state. Then, a centralized mission coordinator screens feasible service nodes using "
---

This paper presents a mixed-dimensional graph-based mission coordination framework for heterogeneous ground-aerial robot teams which performing energy- and payload-constrained agricultural field operations. First, The workspace is represented as a labeled metric graph and connector route nodes in a common planning state. Then, a centralized mission coordinator screens feasible service nodes using battery reserve and payload constraints as well as assigning graph partitions to active robots. It selects prioritized service targets, extracts graph prefixes along shortest paths, and interfaces these prefixes with ground and aerial graph corridor execution models. The framework also considers service dwell times, spray payload depletion and refill, battery discharge and charging, sortie limits, along with deterministic mode transitions among service, return, and charge states. Shortest paths are then passed to an agent-wise model predictive control (MPC) interface for the ground and aerial robots. The results demonstrate that the proposed framework can effectively coordinate heterogeneous agricultural robot teams while remaining suitable for mission-level planning in real time.

[Read the original at arXiv →](https://arxiv.org/abs/2612.24982v1)
