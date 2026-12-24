---
title: "Rethinking Terminal Conditions in Model Predictive Control with Lean Verification"
date: 2026-12-23T16:32:38+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.39465v1"
ext_id: "arxiv:2612.39465v1"
tags: ["hardware", "models"]
summary: "Recursive feasibility and cost descent are basic guarantees of model predictive control (MPC). The classical terminal condition, which requires a terminal control law, is sufficient but not necessary for these guarantees. We define the feasible descent property as recursive feasibility and cost descent from every admissible input sequence, up to an arbitrarily small cost margin. We introduce a fam"
---

Recursive feasibility and cost descent are basic guarantees of model predictive control (MPC). The classical terminal condition, which requires a terminal control law, is sufficient but not necessary for these guarantees. We define the feasible descent property as recursive feasibility and cost descent from every admissible input sequence, up to an arbitrarily small cost margin. We introduce a family of horizon conditions, each sufficient for the feasible descent property. Each horizon condition requires that extending a given horizon by one step does not increase the optimal value at states reachable in a given number of steps. The classical terminal condition implies all the horizon conditions. The family includes a weak terminal condition that does not require a terminal control law. For standard MPC, we show which horizon condition is necessary and sufficient. If MPC commits to inputs of the previous plan and re-optimizes the other inputs, a stronger horizon condition is necessary and sufficient. We determine all implications between the horizon conditions. All theorems are proved in LeanMPC, the first library dedicated to MPC theory in the Lean 4 proof assistant.

[Read the original at arXiv →](https://arxiv.org/abs/2612.39465v1)
