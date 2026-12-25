---
title: "NDGuard: Detecting and Fixing LLM Inference Nondeterminism on Edge NPUs"
date: 2026-12-24T12:18:36+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.40881v1"
ext_id: "arxiv:2612.40881v1"
tags: ["models"]
summary: "On-device language-model agents assume that greedy decoding is deterministic, so the same prompt on the same device should always return the same answer. We show that this assumption fails silently on mobile NPUs. On Qualcomm's Hexagon NPU, across three chip generations and three inference runtimes, identical requests return different answers with no reported error, while the NPUs of four other ve"
---

On-device language-model agents assume that greedy decoding is deterministic, so the same prompt on the same device should always return the same answer. We show that this assumption fails silently on mobile NPUs. On Qualcomm's Hexagon NPU, across three chip generations and three inference runtimes, identical requests return different answers with no reported error, while the NPUs of four other vendors, the CPUs and the GPUs repeat exactly under the same tests. The variation is most common in ordinary agent use, where long prompts run back to back and the chip warms up, but rarely shows up in a short test on a cool chip. On a Snapdragon 8 Elite, ten identical GSM8K passes scored anywhere from 13% to 63%, so a single pass would misrank two configurations 10 points apart in 37% of comparisons. The changed answers are not random, since the same few alternatives return across days and chips. Through controlled ablations we trace the variation in llama.cpp to a timing race at two hand-offs inside the NPU's matrix multiply. A one-line fix removes it on all three NPU generations and returns the model's own answer at 6-10% extra latency on typical prompts (up to 20% on long ones). For runtimes whose code cannot be changed, a risk model predicts from chip temperature when answers are likely to change, and NDGuard, a drop-in proxy, detects a change while it happens by sending one of the application's own prompts twice and then applies a remedy. With the fix, every one of a monitoring agent's 3,560 steps repeated exactly. We release the fixes, NDGuard and a 30-minute stress test for checking any device at https://github.com/Shub-amG-upta/ndguard.

[Read the original at arXiv →](https://arxiv.org/abs/2612.40881v1)
