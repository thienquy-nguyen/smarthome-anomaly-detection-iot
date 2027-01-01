# Lightweight Autoencoder-Based Anomaly Detection for Smart Home IoT Traffic
 
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25868555.svg)](https://doi.org/10.5281/zenodo.25868555)
 
A reproducible, anti-leakage evaluation of lightweight anomaly detection for Smart Home IoT network flows (**CICIoT2023**) under **unseen (zero-day) attacks** and **distribution shifts**.
 
## Overview & Design Principles
- **Strict Anti-Leakage Protocol:** Scalers and anomaly detectors are fitted **exclusively on `BenignTraffic`** (`129,538` flows). **14 entire attack classes** are held out strictly for unseen zero-day evaluation.
- **Fair Flow-Level Evaluation:** All primary comparisons (`IsolationForest` vs. `SmartHomeAE`) are conducted at the **per-flow level** using threshold-independent metrics (`ROC-AUC`, `PR-AUC`) and fixed-FPR operating points (**`Recall @ FPR = 1%`** and **`Recall @ FPR = 5%`**) averaged across **5 random seeds (`42–46`, `mean ± std`)**.
- **Research Integrity:** An exploratory temporal model (`SmartHomeLSTMAE` with sliding windows and adaptive thresholding) is documented transparently under **Ablation & Negative Results**, noting the limitations of applying sequence windowing to shuffled CSV flow extracts.
 
## Repository Structure
```text
smarthome-anomaly-detection-iot/
├── docs/
│   └── threat_model.md               # Threat model, assumptions, and evaluation protocol
├── figures/
│   ├── fig1_phase_comparison.png     # Flow-level comparison: IsolationForest vs. SmartHomeAE (5 seeds)
│   ├── fig1b_recall_at_fpr.png       # Recall @ fixed FPR = 1% and 5% (5 seeds, mean ± std)
│   ├── fig2_stress_test.png          # Noise, feature drop & concept drift stress tests
│   ├── fig3_unseen_breakdown.png     # Per-class unseen attack recall breakdown (14 classes)
│   └── fig4_drift_ablation.png       # Ablation: Static vs. Naive EWMA vs. Robust Median/MAD
├── models/
│   └── smarthome_lstm_ae.pth         # Saved exploratory SmartHomeLSTMAE weights (88.38 KB)
├── notebooks/
│   ├── 01-eda.ipynb                  # Phase 1: EDA, splits & IsolationForest baseline
│   ├── 02-autoencoder-baseline.ipynb # Phase 2: SmartHomeAE, 5-seed eval, stress tests & unseen breakdown
│   └── 03-lstm-ae-adaptive.ipynb     # Ablation: SmartHomeLSTMAE & adaptive thresholding exploration
├── .gitignore
├── LICENSE                           # MIT License
├── README.md
├── paper.bib                         # Bibliography for paper.md
├── paper.md                          # Draft software paper
└── requirements.txt                  # Python dependencies
```
 
## Primary Results: Flow-Level Comparison (5 Seeds, Mean ± Std)
 
Both models were evaluated across the same **5 random seeds (`42–46`)** at the **per-flow level** using the exact same `recall_at_fpr` function. `SmartHomeAE` uses `weight_decay=1e-5` (consistent with stress tests and per-class diagnostics).
 
| Split / Metric | `IsolationForest` (5 seeds) | `SmartHomeAE` (`wd=1e-5`, 29.31 KB, 5 seeds) |
| :--- | :---: | :---: |
| **Known Attacks — ROC-AUC** | `0.9011 ± 0.0238` | **`0.9942 ± 0.0010`** |
| **Known Attacks — PR-AUC** | `0.9953 ± 0.0012` | **`0.9998 ± 0.0000`** |
| **Known Attacks — Recall @ FPR = 1%** | `0.0525 ± 0.0369` | **`0.7952 ± 0.1378`** |
| **Known Attacks — Recall @ FPR = 5%** | `0.3727 ± 0.0261` | **`0.9933 ± 0.0024`** |
| **Known Attacks — F1 @ FPR = 5%** | `0.5420 ± 0.0279` | **`0.9960 ± 0.0012`** |
| **Unseen Attacks — ROC-AUC** | `0.7371 ± 0.0086` | **`0.7976 ± 0.0043`** |
| **Unseen Attacks — PR-AUC** | `0.6681 ± 0.0134` | **`0.7867 ± 0.0054`** |
| **Unseen Attacks — Recall @ FPR = 1%** | `0.0419 ± 0.0046` | **`0.2174 ± 0.0167`** |
| **Unseen Attacks — Recall @ FPR = 5%** | `0.1930 ± 0.0282` | **`0.3801 ± 0.0245`** |
| **Unseen Attacks — F1 @ FPR = 5%** | `0.3065 ± 0.0381` | **`0.5265 ± 0.0254`** |
 
 
![Flow-Level Comparison](figures/fig1_phase_comparison.png)
![Recall at Fixed FPR](figures/fig1b_recall_at_fpr.png)
 
### Per-Seed Breakdown (`SmartHomeAE`, `weight_decay=1e-5`, Flow-Level)
 
| Seed | Known ROC-AUC | Known PR-AUC | Known R@1% | Known R@5% | Unseen ROC-AUC | Unseen PR-AUC | Unseen R@1% | Unseen R@5% |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 42 | 0.9932 | 0.9998 | 0.6337 | 0.9945 | 0.7998 | 0.7794 | 0.1955 | 0.3360 |
| 43 | 0.9946 | 0.9998 | 0.9193 | 0.9900 | 0.7910 | 0.7858 | 0.2362 | 0.3948 |
| 44 | 0.9929 | 0.9998 | 0.6225 | 0.9910 | 0.7941 | 0.7826 | 0.1996 | 0.3715 |
| 45 | 0.9952 | 0.9999 | 0.8716 | 0.9961 | 0.8020 | 0.7929 | 0.2236 | 0.3941 |
| 46 | 0.9953 | 0.9999 | 0.9288 | 0.9951 | 0.8010 | 0.7925 | 0.2320 | 0.4040 |
| **Mean ± Std** | **0.9942 ± 0.0010** | **0.9998 ± 0.0000** | **0.7952 ± 0.1378** | **0.9933 ± 0.0024** | **0.7976 ± 0.0043** | **0.7867 ± 0.0054** | **0.2174 ± 0.0167** | **0.3801 ± 0.0245** |
 
 
---
 
## Robustness Stress Tests (`SmartHomeAE`, Single-Seed Diagnostic)
![Stress Test](figures/fig2_stress_test.png)
 
| Scenario | Precision | Recall | F1 | PR-AUC | FPR (%) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Clean (Known) | 0.9989 | 0.9914 | 0.9951 | 0.9998 | 4.57 |
| Clean (Unseen) | 0.8494 | 0.3218 | 0.4668 | 0.7794 | 4.57 |
| Noise σ=0.05 (Known) | 0.9989 | 0.9919 | 0.9954 | 0.9998 | 4.64 |
| Noise σ=0.10 (Known) | 0.9988 | 0.9926 | 0.9957 | 0.9998 | 4.87 |
| Noise σ=0.20 (Known) | 0.9985 | 0.9945 | 0.9965 | 0.9998 | 6.14 |
| Feature Drop 10% (Known) | 0.9984 | 0.9571 | 0.9773 | 0.9996 | 6.38 |
| Feature Drop 20% (Known) | 0.9977 | 0.9226 | 0.9587 | 0.9993 | 8.58 |
| Concept Drift +0.15σ (Known) | 0.9985 | 0.9940 | 0.9962 | 0.9997 | 6.02 |
| Concept Drift +0.15σ (Unseen) | 0.8285 | 0.3638 | 0.5056 | 0.7727 | 6.02 |
 
---
 
## Per-Class Unseen Attack Breakdown (`SmartHomeAE`, Threshold = `0.2470`)
![Unseen Breakdown](figures/fig3_unseen_breakdown.png)
 
| Attack Type | Samples | Detected | Recall (%) | Mean MSE | Median MSE |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Recon-HostDiscovery | 3,331 | 1,612 | 48.39 | 144.4030 | 0.2217 |
| Recon-PingSweep | 53 | 22 | 41.51 | 2.7143 | 0.1134 |
| Recon-PortScan | 2,082 | 784 | 37.66 | 127.3358 | 0.1304 |
| SqlInjection | 148 | 55 | 37.16 | 0.4838 | 0.1394 |
| Backdoor_Malware | 89 | 33 | 37.08 | 0.4631 | 0.1438 |
| MITM-ArpSpoofing | 7,840 | 2,636 | 33.62 | 1.4420 | 0.1408 |
| Recon-OSScan | 2,433 | 748 | 30.74 | 84.1813 | 0.0833 |
| BrowserHijacking | 134 | 35 | 26.12 | 0.1925 | 0.0882 |
| DNS_Spoofing | 4,570 | 1,047 | 22.91 | 10.5175 | 0.1214 |
| CommandInjection | 119 | 23 | 19.33 | 0.1673 | 0.0936 |
| DictionaryBruteForce | 319 | 49 | 15.36 | 14.6863 | 0.0817 |
| XSS | 103 | 15 | 14.56 | 0.1509 | 0.0839 |
| Uploading_Attack | 33 | 4 | 12.12 | 0.1616 | 0.0690 |
| VulnerabilityScan | 913 | 71 | 7.78 | 2.4704 | 0.0911 |
 
---
 
## Ablation & Negative Results: Sequence Windowing & Adaptive Thresholding (`03-lstm-ae-adaptive.ipynb`)
![Drift Ablation](figures/fig4_drift_ablation.png)
 
We explored a temporal `SmartHomeLSTMAE` (`SEQ_LEN = 10`, `88.38 KB`) and online adaptive thresholding under synthetic `+0.15σ` drift. Due to methodological limitations discovered during review, these results are reported strictly as **negative / ablation findings** rather than primary claims:
 
1. **Shuffled Data & Window Label Imbalance:** CICIoT2023 CSV extracts are shuffled before windowing, so 10-flow windows do not capture genuine chronological order. Assigning a window as "attack" if any constituent flow is malicious yields extreme label imbalance, inflating sequence-level `Precision` and `PR-AUC` to `1.0000` and making window-level metrics non-comparable to flow-level baselines.
2. **Adaptive Thresholding Trade-off:** Under `+0.15σ` drift, naive `EWMA` recall on the mixed stream drops to `0.0937`, consistent with the threshold drifting upward after absorbing undetected attacks. On the separate benign-only stream, its FPR rises to `8.23%`, as its floor (`0.85 τ₀`) allows the threshold to fall below `τ₀`. **Robust Median/MAD** reaches `Recall = 0.4511` at `FPR = 5.78%`, but because its threshold is floored at `τ₀`, it does not outperform the static threshold (`Recall = 0.5402`, `FPR = 5.78%`).
3. **Future Work:** Evaluating true sequential architectures requires re-extracting chronological per-device flows directly from raw CICIoT2023 PCAP captures and benchmarking inference latency on physical edge hardware (e.g., Raspberry Pi 4/5).
 
## Reproducing the Results
- **Data:** CICIoT2023 CSV splits from the Kaggle dataset `himadri07/ciciot2023` (`train`, `validation`, `test`).
- **Environment:** Kaggle notebook, Python 3.13; packages are listed in `requirements.txt`.
- **Order:** run `01` then `02` in the same Kaggle session. Notebook `03` is exploratory and runs independently.
 
## Status
- **Phase 1 (Completed):** EDA, anti-leakage splits, `IsolationForest` flow-level baseline.
- **Phase 2 (Completed):** `SmartHomeAE` (`29.31 KB`), **5-seed flow-level evaluation**, `Recall @ FPR = 1% / 5%`, robustness stress tests, and 14-class unseen attack breakdown.
- **Phase 3 (Ablation / Negative Results):** Exploratory `SmartHomeLSTMAE` & adaptive thresholding documented transparently with limitations and future PCAP roadmap.
 
## License
Released under the [MIT License](LICENSE). The CICIoT2023 dataset is not included and remains subject to its providers’ terms.
 
## How to Cite
Nguyen, T. Q. (2027). *SmartHomeAE: Anti-Leakage Evaluation for IoT Anomaly Detection* (v1.0.0). Zenodo. https://doi.org/10.5281/zenodo.25868555
 
