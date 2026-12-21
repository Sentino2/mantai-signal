---
title: "Formal Assurance Case Semantics"
date: 2026-12-18T14:45:15+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.30883v1"
ext_id: "arxiv:2612.30883v1"
tags: ["hardware", "models"]
summary: "Assurance cases are used across safety- and security-critical industries, and a range of standard notations have been developed to express them. However, these notations are documentation-oriented, for they are designed to communicate an argument to a human reviewer. Thus, notation standards strive to support a wide range of dialectic primitives and patterns, while leaving room for interpretation "
---

Assurance cases are used across safety- and security-critical industries, and a range of standard notations have been developed to express them. However, these notations are documentation-oriented, for they are designed to communicate an argument to a human reviewer. Thus, notation standards strive to support a wide range of dialectic primitives and patterns, while leaving room for interpretation which can rely on the intuition and judgement of human experts. Efforts to give assurance cases a formal footing have proliferated, but they agree neither on notation nor on semantics, and propose specialized automatic analysis processes that don't generalize.   We address this fragmentation by defining a common semantic domain for assurance cases: a minimal, notation-independent graphical model with precise semantics. This normal model is not meant to be used by reviewers, but rather by machines for automated analysis. Humans can still use a standard notation which can then be compiled into the normal model: a process that also forces tool developers to give a precise meaning to the standard notation.   Over the normal model we define three semantics: support, propositional, and quantitative, and two Baconian analysis method that build on the support and propositional semantics. We provide algorithms for semantic and quantitative analysis. We show how common argumentation patterns, including defeaters and direct claim-to-claim relations, can be normalized onto the proposed model. Finally, we provide extensive validation results on synthetic and publicly available test cases.

[Read the original at arXiv →](https://arxiv.org/abs/2612.30883v1)
