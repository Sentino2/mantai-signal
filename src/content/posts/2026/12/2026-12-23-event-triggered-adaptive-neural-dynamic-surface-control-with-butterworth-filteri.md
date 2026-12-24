---
title: "Event-Triggered Adaptive Neural Dynamic Surface Control with Butterworth Filtering for Six-DOF Manipulator Tracking"
date: 2026-12-23T17:32:24+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.39577v1"
ext_id: "arxiv:2612.39577v1"
tags: ["hardware", "models"]
summary: "This paper proposes an event-triggered adaptive neural dynamic surface control scheme with a second-order Butterworth filter (ET-BF-ANDSC) for trajectory tracking of a six-DOF manipulator under dynamic uncertainties and external disturbances. An adaptive radial basis function neural network (RBFNN) approximates the lumped uncertainty, while the Butterworth filter reduces the amplitude of high-freq"
---

This paper proposes an event-triggered adaptive neural dynamic surface control scheme with a second-order Butterworth filter (ET-BF-ANDSC) for trajectory tracking of a six-DOF manipulator under dynamic uncertainties and external disturbances. An adaptive radial basis function neural network (RBFNN) approximates the lumped uncertainty, while the Butterworth filter reduces the amplitude of high-frequency components in the virtual velocity command, avoiding direct differentiation of the original command. The torque command is held between updates, which are triggered when the difference between the candidate and held commands reaches a prescribed threshold. Lyapunov analysis yields sufficient conditions for uniform ultimate boundedness (UUB) and a positive lower bound on inter-event times. In comparative simulations, event-triggered updating reduces the number of torque-command updates by 52.9%, with both schemes yielding an all-joint position RMSE of 0.07467 rad over the disturbed interval. Compared with first-order filtering, Butterworth filtering yields stronger high-frequency attenuation and up to 4.25% lower normalized RMS torque rate, with greater phase lag.

[Read the original at arXiv →](https://arxiv.org/abs/2612.39577v1)
