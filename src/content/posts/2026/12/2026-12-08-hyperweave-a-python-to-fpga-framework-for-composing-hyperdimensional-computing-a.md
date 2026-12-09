---
title: "HyperWeave: A Python-to-FPGA Framework for Composing Hyperdimensional Computing Applications"
date: 2026-12-08T18:09:15+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.13618v1"
ext_id: "arxiv:2612.13618v1"
tags: ["hardware", "models"]
summary: "Hyperdimensional computing (HDC) is a brain-inspired computing paradigm that performs element-wise operations over high-dimensional vectors, often using low-precision arithmetic. This makes it well-suited for FPGA acceleration. Existing HDC-FPGA frameworks lack either application-level composability or automatic hardware optimization. With composability, users can weave (construct) applications us"
---

Hyperdimensional computing (HDC) is a brain-inspired computing paradigm that performs element-wise operations over high-dimensional vectors, often using low-precision arithmetic. This makes it well-suited for FPGA acceleration. Existing HDC-FPGA frameworks lack either application-level composability or automatic hardware optimization. With composability, users can weave (construct) applications using reusable HDC operations, whereas with automatic optimization, the FPGA implementation is optimized without manual intervention. We present HyperWeave, a Python-to-FPGA framework in which users compose HDC applications from Python APIs. Each Python API maps to a parameterized HLS library function, while design-space exploration (DSE) automatically optimizes the resulting FPGA implementation under resource constraints. We further develop FPGA-optimized architectures for on-the-fly hypervector generation, recurrence-based spatial encoding, and packed streaming similarity search. Across four applications, HyperWeave achieves up to 27.47x and 15.39x speedup over optimized CPU and GPU baselines, respectively, demonstrating strong performance. HyperWeave further improves user productivity via reduced programming and FPGA design-space exploration effort. It also enables portability, retargeting the same user application and DSE flow across datacenter and edge FPGAs. HyperWeave code will be open-sourced.

[Read the original at arXiv →](https://arxiv.org/abs/2612.13618v1)
