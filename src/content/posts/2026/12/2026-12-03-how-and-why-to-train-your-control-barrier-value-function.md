---
title: "How and Why to Train Your Control Barrier-Value Function"
date: 2026-12-03T18:40:01+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.06244v1"
ext_id: "arxiv:2612.06244v1"
tags: ["hardware", "security"]
summary: "Approximation errors in learned Control Barrier Functions (CBFs) can make the Quadratic Program (QP) of a safety filter infeasible. Relaxing the barrier condition with a slack improves feasibility, but it can allow the system to drift towards an obstacle. Typical methods combining Hamilton-Jacobi reachability and Reinforcement Learning (RL) produce CBFs that are particularly vulnerable to this tra"
---

Approximation errors in learned Control Barrier Functions (CBFs) can make the Quadratic Program (QP) of a safety filter infeasible. Relaxing the barrier condition with a slack improves feasibility, but it can allow the system to drift towards an obstacle. Typical methods combining Hamilton-Jacobi reachability and Reinforcement Learning (RL) produce CBFs that are particularly vulnerable to this tradeoff, as they lack recovery guarantees outside of the certified set. In this work, we propose to use RL to instead learn Control Barrier-Value Functions (CBVFs), which we show are able to ease this trade-off thanks to desirable recovery properties. However, because the Bellman Equation for CBVFs does not contract, we solve it with finite-horizon RL, producing a time-dependent value function. To obtain a time-invariant safety filter, we then freeze the learned value function at a time selected using empirical residuals. We also derive how much padding around the obstacle is needed for safety given some slack and an upper bound on the learning error. We first study a simple Dubins car example to illustrate how learning CBVFs alleviates this slack-drift trade-off. Further experiments on systems with up to 16 states demonstrate scalability and competitive performance compared with existing approaches.

[Read the original at arXiv →](https://arxiv.org/abs/2612.06244v1)
