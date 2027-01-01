---
title: 'SmartHomeAE: A Reproducible Anti-Leakage Benchmark for Lightweight Smart Home IoT Anomaly Detection'
tags:
  - Python
  - PyTorch
  - IoT security
  - anomaly detection
  - autoencoder
  - reproducibility
  - CICIoT2023
authors:
  - name: Nguyễn Thiên Quý
    affiliation: 1
affiliations:
 - name: Faculty of Electrical and Electronic Engineering, Vietnam Aviation Academy (VAA), Ho Chi Minh City, Vietnam
   index: 1
date: 01 January 2027
bibliography: paper.bib
---

# Summary

Smart Home Internet of Things (IoT) networks operate under strict gateway resource constraints while facing evolving zero-day threats. `SmartHomeAE` is an open-source, reproducible benchmarking suite built on **CICIoT2023** [@neto2023ciciot2023] that enforces a strict anti-leakage evaluation protocol for lightweight anomaly detection. Feature scalers and models are trained exclusively on `BenignTraffic` (`129,538` flows), while **14 entire attack classes** are held out strictly for unseen zero-day evaluation.

The repository compares a classical `IsolationForest` baseline [@liu2008isolation] against a compact PyTorch [@paszke2019pytorch] Autoencoder (`SmartHomeAE`, `29.31 KB` weight footprint, `weight_decay = 1e-5`) across the same **5 random seeds (`42–46`)** at the per-flow level using threshold-independent ranking (`ROC-AUC`, `PR-AUC`) and fixed False Positive Rate operating points (`Recall @ FPR = 1%` and `5%`).

# Statement of Need

Machine learning evaluations in cybersecurity frequently suffer from subtle pitfalls—including global feature scaling leakage, misleading F1-scores under extreme class imbalance, and single-seed reporting [@arp2022dos; @apruzzese2023role]. In the Known Attacks split of CICIoT2023, approximately `97.6%` of flows are malicious, meaning a trivial classifier predicting all flows as attacks achieves an F1-score near `0.988`.

`SmartHomeAE` addresses these issues by providing:
- A clean, self-contained evaluation pipeline enforcing strict benign-only fitting and zero-day class hold-outs.
- Standardized multi-seed, fixed-FPR benchmarking (`recall_at_fpr`) comparing `IsolationForest` and `SmartHomeAE` fairly.
- Robustness stress tests (Gaussian noise, random feature drop, and synthetic `+0.15σ` concept drift) and per-class unseen MSE diagnostics across all 14 held-out attack classes.
- Transparent documentation of **negative/ablation results** (`SmartHomeLSTMAE` with sliding windows on shuffled CSV extracts, and `Naive EWMA` vs. `Robust Median/MAD` [@rousseeuw1993alternatives] adaptive thresholding).

# Key Findings

Across 5 random seeds (`42–46`, `mean ± std`), `SmartHomeAE` (`wd=1e-5`) outperforms `IsolationForest` on all flow-level metrics:
- **Known Attacks:** `ROC-AUC` improves from `0.9011 ± 0.0238` to `0.9942 ± 0.0010`; `Recall @ FPR = 1%` rises from `0.0525 ± 0.0369` to `0.7952 ± 0.1378`; `Recall @ FPR = 5%` rises from `0.3727 ± 0.0261` to `0.9933 ± 0.0024`.
- **Unseen Attacks (14 classes):** `ROC-AUC` improves from `0.7371 ± 0.0086` to `0.7976 ± 0.0043`; `Recall @ FPR = 1%` grows more than fivefold (`0.0419 ± 0.0046` to `0.2174 ± 0.0167`); `Recall @ FPR = 5%` nearly doubles (`0.1930 ± 0.0282` to `0.3801 ± 0.0245`).

In contrast to ensemble or per-device deep architectures such as Kitsune [@mirsky2018kitsune] and N-BaIoT [@meidan2018nbaiot], `SmartHomeAE` provides a minimal, easily reproducible single-model benchmark designed for transparent comparison and educational/research reuse.

# References
