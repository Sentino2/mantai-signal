---
title: "Resilient Data Center Thermal Management: Cyberattacks and Real-Time Detection in Data-Center Cooling"
date: 2026-12-28T17:24:47+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.45191v1"
ext_id: "arxiv:2612.45191v1"
tags: ["hardware", "models"]
summary: "The expansion of artificial intelligence and cloud services increases the need for secure, energy-efficient data-center cooling. However, false temperature readings or altered commands can change chiller power as the cooling plant responds, complicating attack assessment and detection. This paper develops a closed-loop evaluation framework and a method that pairs a physical detector (Physics multi"
---

The expansion of artificial intelligence and cloud services increases the need for secure, energy-efficient data-center cooling. However, false temperature readings or altered commands can change chiller power as the cooling plant responds, complicating attack assessment and detection. This paper develops a closed-loop evaluation framework and a method that pairs a physical detector (Physics multiview) with a graph-constrained predictor (Physics--Control Graph--VARX). Either can trigger an alarm; the graph model ranks likely attack targets at that instant. A simulation case study uses AlphaDataCenterCooling, a seven-day load and weather trace, and fourteen sensor and command attack scenarios, each simulated at four start times. We compare the pair with its individual components and with linear and nonlinear predictors. Results show that attacks can change aggregate chiller electric power in either direction, while physical diagnosis and temporal prediction provide complementary coverage. The proposed method detects 51 of 54 observable events and ranks an attacked variable among the top three in 49 of the 54.

[Read the original at arXiv →](https://arxiv.org/abs/2612.45191v1)
