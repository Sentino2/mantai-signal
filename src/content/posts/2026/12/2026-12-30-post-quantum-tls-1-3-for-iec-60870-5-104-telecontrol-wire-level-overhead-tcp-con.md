---
title: "Post-Quantum TLS 1.3 for IEC 60870-5-104 Telecontrol: Wire-Level Overhead, TCP Congestion Window Stalls, and Mitigation Analysis"
date: 2026-12-30T17:48:42+00:00
source: "arXiv"
source_url: "https://arxiv.org/abs/2612.48965v1"
ext_id: "arxiv:2612.48965v1"
tags: ["hardware", "industrial", "security"]
summary: "Power grid telecontrol links using IEC 60870-5-104 (IEC 104) can stay in service for 15-25 years, leaving recorded traffic exposed to 'harvest now, decrypt later' attacks and future credentials vulnerable to quantum forgery. Unlike standard websites that usually authenticate only the server, IEC 62351-3 requires mutual TLS (mTLS), where both the control center and the substation device verify each"
---

Power grid telecontrol links using IEC 60870-5-104 (IEC 104) can stay in service for 15-25 years, leaving recorded traffic exposed to "harvest now, decrypt later" attacks and future credentials vulnerable to quantum forgery. Unlike standard websites that usually authenticate only the server, IEC 62351-3 requires mutual TLS (mTLS), where both the control center and the substation device verify each other. Today's deployments already span multiple legacy cryptographic options. This paper compares post-quantum cryptography (PQC) candidates (FIPS 203 ML-KEM and FIPS 204 ML-DSA), hybrid combinations, and classical baselines integrated into an active IEC 104 stack (OpenSSL 3.5.10 in tinyRTU) across 15 mTLS profiles. We evaluated how connection setup and session startup behave under realistic network and hardware conditions, varying link speeds (19.2 kbit/s to 1 Mbit/s), 2% packet loss, tunnel packet-size limits, TCP initial congestion windows (IW), certificate-chain depths, socket write coalescing (TCP_CORK), and reconnect/resumption strategies (PSK), using experiments on a laptop (Linux/WSL2) and between the laptop and a Raspberry Pi 3 A+ representing constrained substation hardware. Results show that hybrid MLKEM with ECDSA prevents immediate decryption risks without adding extra wide-area stalls on 100 ms links, whereas larger ML-DSA certificate chains can exceed TCP's 10-packet startup allowance and add 100-200 ms delays. Coalescing writes with TCP_CORK, pruning certificate chains, and using PSK resumption reduce these stalls under favorable limits, while sub-64 kbit/s links become serialization-bound (up to 6.1 s at 64 kbit/s and 19.51 s in a preliminary 19.2 kbit/s check) and Raspberry Pi 3 A+ handshakes complete in 18.6-22.6 ms.

[Read the original at arXiv →](https://arxiv.org/abs/2612.48965v1)
