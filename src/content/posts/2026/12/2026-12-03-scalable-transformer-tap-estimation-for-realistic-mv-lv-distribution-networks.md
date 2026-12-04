---
title: "Scalable Transformer Tap Estimation for Realistic MV/LV Distribution Networks"
date: 2026-12-03T16:48:28+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.06052v1"
ext_id: "arxiv:2612.06052v1"
tags: ["hardware", "models"]
summary: "Transformer tap positions are critical parameters in medium-voltage/low-voltage distribution system analysis, yet the positions recorded in utility databases are often missing, outdated, or incorrect. This degrades the accuracy of distribution system state estimation and weakens the reliability of downstream monitoring and control applications. This paper proposes a scalable tap estimation method "
---

Transformer tap positions are critical parameters in medium-voltage/low-voltage distribution system analysis, yet the positions recorded in utility databases are often missing, outdated, or incorrect. This degrades the accuracy of distribution system state estimation and weakens the reliability of downstream monitoring and control applications. This paper proposes a scalable tap estimation method for realistic unbalanced distribution networks based on state vector augmentation: the transformer taps are added as continuous variables to a single state estimation problem and estimated together with the network state. A discrete variant is also formulated, and both are compared with brute-force and greedy search methods on a realistic Australian distribution network with 30 transformers, under multiple measurement conditions. The continuous method achieves high tap estimation accuracy when customer-level smart meter measurements are available, with substantially lower computational effort and robustness to noise. The discrete variant, particularly when warm-started with the continuous solution, achieves the highest accuracy in most scenarios at a considerably higher computational cost. Correcting the tap positions substantially reduces voltage magnitude estimation errors and improves the reliability of voltage limit violation detection. This allows utilities to assess whether their present measurement infrastructure is sufficient to identify the tap positions.

[Read the original at arXiv →](https://arxiv.org/abs/2612.06052v1)
