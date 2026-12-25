---
title: "Remedial-Action Catalogues for Real-Time Topology Control"
date: 2026-12-24T15:26:40+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.41121v1"
ext_id: "arxiv:2612.41121v1"
tags: ["hardware"]
summary: "Topology control by busbar splitting is an almost cost-free remedial action against congestion. In real-time operation, every candidate action has to be verified by an AC power flow. Since the full action space is far too large for this, an agent can only consider a small catalogue of actions, usually those that a greedy expert selects most frequently. We show that the selection of the catalogue m"
---

Topology control by busbar splitting is an almost cost-free remedial action against congestion. In real-time operation, every candidate action has to be verified by an AC power flow. Since the full action space is far too large for this, an agent can only consider a small catalogue of actions, usually those that a greedy expert selects most frequently. We show that the selection of the catalogue matters as much as its size. First, we select the actions jointly as a submodular cover, which rewards each action only for its marginal gain. The resulting catalogue reaches or exceeds the score of a frequency-based catalogue eight times its size with about one tenth of the computation time per decision. Second, a line-wise decomposition reduces the AC simulations per decision by more than an order of magnitude without a significantly lower score. Third, a pair search that ranks all combinations of the simulated actions with the superposition theorem and verifies only the ten best increases the mean score of every catalogue at almost no additional cost. Finally, a DC screening of the full action space scores lower than a catalogue with the same number of AC simulations. All results are obtained on two L2RPN benchmark grids based on the IEEE 118-bus system.

[Read the original at arXiv →](https://arxiv.org/abs/2612.41121v1)
