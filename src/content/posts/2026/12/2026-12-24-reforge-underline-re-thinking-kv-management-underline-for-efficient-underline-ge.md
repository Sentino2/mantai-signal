---
title: "REFORGE: \underline{Re}thinking KV Management \underline{for} Efficient \underline{Ge}nerative Recommendation Serving"
date: 2026-12-24T13:46:23+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.40988v1"
ext_id: "arxiv:2612.40988v1"
tags: ["models"]
summary: "Generative recommendation (GR) has emerged as a promising paradigm for ranking over long user interaction histories, but efficient serving still remains challenging. Existing systems mainly follow two paradigms: full recomputation incurs excessive online NPU computation, while full KV caching reduces computation at the cost of a prohibitive cache footprint and expensive remote KV accesses. Moreove"
---

Generative recommendation (GR) has emerged as a promising paradigm for ranking over long user interaction histories, but efficient serving still remains challenging. Existing systems mainly follow two paradigms: full recomputation incurs excessive online NPU computation, while full KV caching reduces computation at the cost of a prohibitive cache footprint and expensive remote KV accesses. Moreover, KV cache optimizations from LLM serving rely on shared or similar content across requests and do not capture the heterogeneous structure of the GR history KV cache.   To enable efficient long-history GR serving, we present REFORGE, a system that jointly optimizes KV management and NPU configuration. Our key insight is to manage action-KV and item-KV differently: the small action space enables intra-user reuse, while the large item space calls for hybrid caching and recomputation. Based on this insight, REFORGE makes three contributions. First, it reuses highly similar action-KV within local history windows, reducing redundant storage and memory accesses while preserving recommendation quality. Second, it combines user-activity-aware KV placement with cost-guided selective item-KV recomputation, balancing remote KV access and NPU computation. Third, it introduces an area-normalized Cube/Vector cycle metric and searches area- and power-constrained NPU configurations that better match GR execution. Evaluations on real-world recommendation datasets show that REFORGE improves serving throughput by an average of $3.035\times$ over full KV caching with negligible accuracy loss.

[Read the original at arXiv →](https://arxiv.org/abs/2612.40988v1)
