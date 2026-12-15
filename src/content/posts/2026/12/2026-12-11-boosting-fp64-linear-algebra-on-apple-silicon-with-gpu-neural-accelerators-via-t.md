---
title: "Boosting FP64 Linear Algebra on Apple Silicon with GPU Neural Accelerators via the Ozaki-II Scheme"
date: 2026-12-11T16:28:15+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.18788v1"
ext_id: "arxiv:2612.18788v1"
tags: ["hardware", "models"]
summary: "Apple's Pro and Max chips give their CPUs far more memory bandwidth than most consumer x86 processors: on an Apple M5 Pro, the 18 CPU cores sustain 255 GB/s from DRAM, a level usually associated with server sockets. Bandwidth-bound scientific kernels run well as a result, but dense FP64 linear algebra is limited by arithmetic: even with the matrix units of Arm's Scalable Matrix Extension (SME), th"
---

Apple's Pro and Max chips give their CPUs far more memory bandwidth than most consumer x86 processors: on an Apple M5 Pro, the 18 CPU cores sustain 255 GB/s from DRAM, a level usually associated with server sockets. Bandwidth-bound scientific kernels run well as a result, but dense FP64 linear algebra is limited by arithmetic: even with the matrix units of Arm's Scalable Matrix Extension (SME), the CPU's modeled FP64 ceiling is 1.68 TFLOPS, and Apple's Accelerate library sustains 0.52 TFLOPS in DGEMM at order 8192. The Neural Accelerators that Metal 4 exposes on M5-generation GPUs offer a way past this limit: like other matrix units, they gain more throughput from narrower operands than operand width alone predicts, reaching 60.4 TOPS in INT8, 7.6x the GPU's FP32 vector rate. To turn this integer throughput into FP64, the Ozaki-II scheme reduces an FP64 matrix product to s INT8 matrix products modulo pairwise coprime integers; on large matrices, the encoding and reconstruction around these products cost little in comparison, so effective FP64 throughput approaches 1/s of the INT8 rate. In this paper, we present Metal-Ozaki-FP64, an open-source library built on this path. At s = 16 and order 8192, real DGEMM reaches 3.57 TFLOPS, 95% of this bound, 6.9x Accelerate and 2.1x the CPU's FP64 ceiling. Because arithmetic modulo each modulus is exact, Ozaki-II also admits subcubic algorithms such as Strassen-Winograd and Smirnov, which raise throughput by 13-19% at orders 12k to 16k without changing any output bit. We also provide a three-stage dense linear solver that refines low-precision GPU factorizations in FP64. On well-conditioned systems of order 16k with one right-hand side, it reaches effective rates of 9.1 TFLOPS for LU and 10.9 TFLOPS for Cholesky, 20-23x Accelerate and 10.7-14.0x our SME+NEON CPU solver.

[Read the original at arXiv →](https://arxiv.org/abs/2612.18788v1)
