---
title: "CNMSearch: Residency-Preserving Whole-Program Compilation for Compute-Near-Memory Systems"
date: 2026-12-15T10:43:59+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.24197v1"
ext_id: "arxiv:2612.24197v1"
tags: ["models"]
summary: "Compute-near-memory (CNM) systems place compute units next to DRAM banks, and memory vendors now build them, from UPMEM's PIM-enabled DIMMs to Samsung's AxDIMM and SK hynix's AiMX. Their advantage over the host CPU depends off how much of an operator's data is already resident on the compute units that execute it, because sending that data to the device is no faster than the CPU reading it from me"
---

Compute-near-memory (CNM) systems place compute units next to DRAM banks, and memory vendors now build them, from UPMEM's PIM-enabled DIMMs to Samsung's AxDIMM and SK hynix's AiMX. Their advantage over the host CPU depends off how much of an operator's data is already resident on the compute units that execute it, because sending that data to the device is no faster than the CPU reading it from memory. Existing compilers decide offloading separately from core allocation, and most of them tune each operator in isolation, overlooking opportunities to retain data across operators. As a result, weights may be evicted and redistributed between consecutive operators, introducing data transfers that can outweigh the benefits of computation near memory.   We present CNMSearch, an MLIR-based compiler that jointly allocates device cores across the entire program, enables operators to share core groups to keep their weights resident, and offloads operators only when doing so is beneficial under the resulting allocation. To make this practical, CNMSearch estimates the latency of each operator at every core count without running it off the device, by searching a schedule space derived from the operator against a cost model that accounts for host--device transfers. We evaluate CNMSearch off a real UPMEM system across multiple workloads. On single-operator benchmarks, the kernels it generates are on average 11% faster than those of the ATiM autotuner, which measures every candidate on the device, and at worst 5% slower. On end-to-end transformer models, where OptiPIM's allocation runs at 0.11$\times$ the speed of the host CPU and PIM-LLM's keeps every layer on the host, the binaries of CNMSearch are up to 1.30$\times$ faster than the host (1.1$\times$ on average), a gain that comes mostly from running host and device concurrently.

[Read the original at arXiv →](https://arxiv.org/abs/2612.24197v1)
