---
title: "Where would one more charging socket help? A matching-based case study"
date: 2026-12-02T16:22:26+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.04104v1"
ext_id: "arxiv:2612.04104v1"
tags: ["hardware", "traction"]
summary: "We study where a charging network should add one socket when drivers have individual travel limits, connector compatibility and charging budgets. A reservation platform represents these constraints as a bipartite graph of acceptable vehicle-port pairs, which we turn into a planning tool. Hall's theorem certifies whether every driver can be served and, when it fails, names the drivers responsible: "
---

We study where a charging network should add one socket when drivers have individual travel limits, connector compatibility and charging budgets. A reservation platform represents these constraints as a bipartite graph of acceptable vehicle-port pairs, which we turn into a planning tool. Hall's theorem certifies whether every driver can be served and, when it fails, names the drivers responsible: a group with fewer acceptable ports than members. A degree count gives a quick sufficient test. When acceptable sets are nested in price-cap order, a prefix count is exact and returns the number of drivers left unserved. That separates what tariffs cost from what travel range costs. One alternating search from the unserved drivers finds every existing site where one identical socket would serve another driver. We put these tools into a planning protocol. It selects a site on one set of simulated demand layouts, checks it on held-out layouts and street-network distances, then asks what the site's connection can deliver. We run it on an archived public charging inventory of Washington, DC. The selected site's extra socket serves one more driver in 73 of 96 held-out batches. A matched comparison site helps in none. Energy tells a different story: the 14.4 kW supply at the selected site is fixed, so a third socket splits it three ways. The site then delivers more energy but completes fewer charges. Rather than an actual site recommendation, we report this study as a worked demonstration on archived data from a real urban network.

[Read the original at arXiv →](https://arxiv.org/abs/2612.04104v1)
