---
title: "Model-Based Reinforcement Learning Through Hybrid Transitions"
date: 2026-12-10T17:51:43+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.17195v1"
ext_id: "arxiv:2612.17195v1"
tags: ["hardware", "models"]
summary: "First-order model-based reinforcement learning (MBRL) trains robot policies efficiently by propagating gradients through a differentiable simulator. Contact-rich dynamics, however, are hybrid, and even a soft-contact simulator such as MuJoCo switches on contact forces abruptly when a contact engages. For a given policy, a small change in the parameters leads to a small change in the actions that, "
---

First-order model-based reinforcement learning (MBRL) trains robot policies efficiently by propagating gradients through a differentiable simulator. Contact-rich dynamics, however, are hybrid, and even a soft-contact simulator such as MuJoCo switches on contact forces abruptly when a contact engages. For a given policy, a small change in the parameters leads to a small change in the actions that, however, triggers a corresponding shift in contact times. Standard automatic differentiation ignores this effect and holds every contact time fixed. This drops a first-order term at every transition. Hybrid systems theory accounts for shifted transition times with the saltation matrix, which in recent work was chained through open-loop trajectories. We extend this correction to closed-loop policies and show that it reduces to a local change in backpropagation at each transition, applying in principle to any method that differentiates through a simulator. Every quantity needed for the correction is extracted directly from MuJoCo MJX and inserted strictly in the backward pass, leaving the forward physics unchanged. We regularize the correction at grazing and resting contacts, and an ablation study was conducted to show that this regularization is necessary. We demonstrate the method on two commercial robots in simulation. On the Unitree Go1 quadruped and G1 humanoid, the short-horizon actor-critic algorithm (SHAC) reaches about 20% higher mean return with the corrected gradient than with the standard one, and none of its runs fail, against a quarter of the standard runs on the G1. It reaches similar returns with 21-64x fewer samples than PPO and 3-8x fewer than SAC. Project page: https://mbrl-through-hybrid-transitions.netlify.app

[Read the original at arXiv →](https://arxiv.org/abs/2612.17195v1)
