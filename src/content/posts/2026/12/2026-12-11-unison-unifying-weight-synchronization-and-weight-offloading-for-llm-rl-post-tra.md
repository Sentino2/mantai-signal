---
title: "Unison: Unifying Weight Synchronization and Weight Offloading for LLM RL Post-Training via CXL Memory Pool"
date: 2026-12-11T07:28:48+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.18092v1"
ext_id: "arxiv:2612.18092v1"
tags: ["models"]
summary: "Reinforcement learning (RL) post-training of large language models runs a trainer and rollout workers on dedicated GPUs, so the rollout workers must obtain the updated weights after every update. We observe that the weight transfer in existing RL systems is highly inefficient: it moves bytes that the reader does not need, moves weights that do not change, and moves offloaded bytes unnecessarily. W"
---

Reinforcement learning (RL) post-training of large language models runs a trainer and rollout workers on dedicated GPUs, so the rollout workers must obtain the updated weights after every update. We observe that the weight transfer in existing RL systems is highly inefficient: it moves bytes that the reader does not need, moves weights that do not change, and moves offloaded bytes unnecessarily. We argue that weight synchronization should be treated as a weight sharing problem, not a weight transfer problem. We present Unison, a unified weight pool: one copy of the weights in a CXL memory pool serving as both the trainer's offload tier and weight sharing tier. The trainer updates the copy in place, and each rollout worker reads only its own shard of each tensor, or only the changed elements, without the need of building a communication group or a predetermined transfer plan. We implement Unison and evaluate it on a multi-node GPU cluster with a real CXL memory pool. Compared to state-of-the-art weight transfer systems, Unison shortens the weight synchronization time by up to 4.0x with 400 Gbps RDMA and 5.2x with 200 Gbps RDMA on full weight synchronization, and by up to 7.8x and 109x on sparse weight synchronization.

[Read the original at arXiv →](https://arxiv.org/abs/2612.18092v1)
