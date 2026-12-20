---
title: "Integral Directional Forgetting Control of a Robot Manipulator with Time-Varying Parameters"
date: 2026-12-17T18:50:52+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.29392v1"
ext_id: "arxiv:2612.29392v1"
tags: ["hardware", "models", "security"]
summary: "Adaptive control estimates unknown parameters in uncertain nonlinear systems to improve tracking performance. Memory regressor extension (MRE) methods accumulate and strategically exploit input-output data to relax restrictive excitation requirements. Within MRE methods, forgetting-based MRE selectively discounts stored data to accommodate changing dynamics. However, traditional exponential forget"
---

Adaptive control estimates unknown parameters in uncertain nonlinear systems to improve tracking performance. Memory regressor extension (MRE) methods accumulate and strategically exploit input-output data to relax restrictive excitation requirements. Within MRE methods, forgetting-based MRE selectively discounts stored data to accommodate changing dynamics. However, traditional exponential forgetting uniformly decays stored information, causing estimator windup and degradation of parameter estimates under poor excitation. Directional forgetting (DF) selectively discards data to reduce estimator windup. However, existing DF methods are generally limited to first-order dynamics, require exact model knowledge, or neglect closed-loop tracking. This paper presents a nonlinear adaptive controller with oblique DF for uncertain Euler-Lagrange systems with time-varying parameters modeled as piecewise-constant. The developed method uses integral data-driven regressors to eliminate the need for second-order derivatives while achieving simultaneous kinematic tracking and parameter estimation. A Lyapunov-based analysis proves global exponential tracking and convergence of parameter estimates under finite excitation over an initial interval and persistent excitation only within the excited subspace thereafter. In experiments on a two-link planar robot manipulator, the developed method shortens parameter-estimation convergence time by 44-50% versus integral concurrent learning and 29-34% versus exponential forgetting (p<0.05), with faster tracking convergence, up to 25% lower steady-state tracking errors at comparable control effort, and reliable parameter recovery under load changes.

[Read the original at arXiv →](https://arxiv.org/abs/2612.29392v1)
