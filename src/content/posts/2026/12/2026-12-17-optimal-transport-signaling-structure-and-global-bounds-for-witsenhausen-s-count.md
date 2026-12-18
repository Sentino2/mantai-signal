---
title: "Optimal Transport, Signaling Structure and Global Bounds for Witsenhausen's Counterexample"
date: 2026-12-17T18:17:18+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.29310v1"
ext_id: "arxiv:2612.29310v1"
tags: ["hardware"]
summary: "In Witsenhausen's counterexample, one controller (the sender) moves the state and the other (the receiver) estimates it from a noisy observation. The receiver's estimation problem depends only on the distribution of the state after the sender acts. While optimal transport determines the minimum control cost for any prescribed distribution, choosing the distribution itself is more difficult because"
---

In Witsenhausen's counterexample, one controller (the sender) moves the state and the other (the receiver) estimates it from a noisy observation. The receiver's estimation problem depends only on the distribution of the state after the sender acts. While optimal transport determines the minimum control cost for any prescribed distribution, choosing the distribution itself is more difficult because even a small change can alter the receiver's best estimate at every observation. To study such changes, we develop a variational framework based on a calculus for Gaussian mixtures. At its core is a bilinear form that quantifies how perturbations in different parts of the sender's policy interact when the receiver refits its estimator. Combining this form with an exact transport identity, we show that refitting cannot fully offset the second-order cost of moving any finite set of thresholds at which an optimal sender's action jumps. From the tradeoff between a single estimator's errors at different actions, we derive lower bounds on the cost without assuming symmetry or limiting the number of thresholds. At Witsenhausen's original parameters $k=1/5$ and $σ=5$, we use these bounds in a Bellman comparison to show that every optimal sender has a version with gently rising steps separated by large upward jumps near the origin. Comparing the costs on either side of each jump then certifies a global lower bound of $0.1669091$, placing the cost of an explicit policy within $0.01\%$ of the minimum.

[Read the original at arXiv →](https://arxiv.org/abs/2612.29310v1)
