---
title: "Can Area and Delay Feedback Improve Four-Run Logic Synthesis?"
date: 2026-12-07T16:52:41+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.11467v1"
ext_id: "arxiv:2612.11467v1"
tags: ["models"]
summary: "A designer with four synthesis attempts can commit to four recipes in advance or use the first two outcomes to choose the last two. We tested both strategies on mapped area-delay product (ADP). We fitted the policies on 19 OpenABC-D circuits and evaluated them on 23 circuits from 12 held-out groups. Relative to a fixed portfolio, the mean ADP gain from using separate area and delay changes was -6."
---

A designer with four synthesis attempts can commit to four recipes in advance or use the first two outcomes to choose the last two. We tested both strategies on mapped area-delay product (ADP). We fitted the policies on 19 OpenABC-D circuits and evaluated them on 23 circuits from 12 held-out groups. Relative to a fixed portfolio, the mean ADP gain from using separate area and delay changes was -6.77% (97.5% paired interval [-18.47,+4.94]%). Relative to a policy using only the change in ADP, the gain was -0.81% ([-2.40,+0.78]%). Both intervals were inconclusive under the prespecified $\pm 1\%$ decision rule. For the second comparison, the upper bound excludes a 1% mean benefit under the group-level assumptions, while the lower bound permits a practical loss. The extra coordinate changed the final recipe pair on eight circuits and improved the winner on one of them. The fixed portfolio had the smallest observed mean gap to the best of 1,500 archived recipes (45.60%). On four external circuits, all 100 attempts passed equivalence checking. Both adaptive policies retained a winner from their first pair on every circuit. Each live timing describes one invocation per setting on a shared WSL2 host.

[Read the original at arXiv →](https://arxiv.org/abs/2612.11467v1)
