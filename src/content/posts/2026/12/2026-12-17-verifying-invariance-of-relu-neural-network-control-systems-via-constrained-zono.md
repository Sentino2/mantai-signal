---
title: "Verifying Invariance of ReLU Neural Network Control Systems via Constrained Zonotopes"
date: 2026-12-17T18:41:34+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.29361v1"
ext_id: "arxiv:2612.29361v1"
tags: ["hardware", "models"]
summary: "Forward invariance ensures that trajectories starting in a prescribed set remain in that set for all future time. Verifying this property for neural network control systems (NNCSs) is challenging due to the nonlinear closed-loop dynamics induced by neural network controllers. This paper develops an optimization-based approach for verifying forward invariance of constrained zonotopes (CZs) for disc"
---

Forward invariance ensures that trajectories starting in a prescribed set remain in that set for all future time. Verifying this property for neural network control systems (NNCSs) is challenging due to the nonlinear closed-loop dynamics induced by neural network controllers. This paper develops an optimization-based approach for verifying forward invariance of constrained zonotopes (CZs) for discrete-time linear plants controlled by ReLU feedforward neural networks. Using an exact hybrid zonotope (HZ) representation of the one-step forward reachable set, forward invariance is equivalent to containment of its convex hull in the prescribed CZ. We derive an exact mixed-integer linear programming (MILP) formulation for CZ containment and sufficient linear programming (LP) conditions based on MILP relaxations and global affine mappings between CZ factor spaces. These conditions operate directly on CZ representations without conversion to other set representations. We also establish conditions under which the affine-mapping LP test is necessary and sufficient. Furthermore, we develop a lift-and-project construction of a nested hierarchy of CZ overapproximations of the convex hull of an HZ, which becomes exact at the final level. Combining these results yields a sound, complete, and finitely terminating algorithm for forward invariance verification. Numerical examples evaluate the conservatism and computational costs of the proposed containment conditions, illustrate the progressive tightening of the convex-hull approximations, and demonstrate forward invariance verification for an NNCS.

[Read the original at arXiv →](https://arxiv.org/abs/2612.29361v1)
