# Lightweight Autoencoder-Based Anomaly Detection for Smart Home IoT Traffic Under Unseen Attacks and Distribution Shifts

Research project investigating lightweight, reproducible anomaly detection for Smart Home IoT network traffic under **unseen (zero-day) attacks** and **concept drift**.

## Motivation
Smart Home ecosystems rely heavily on interconnected devices such as IP cameras, smart locks, and voice assistants. Traditional signature-based or static anomaly detectors often struggle with:
1. High **False Positive Rates (FPR)** during benign behavioral shifts (e.g., firmware updates, video streaming).
2. Poor generalization to **unseen attack families** not present during training.
3. Computational constraints on local home gateways / edge devices.

## Methodology Overview
- **Dataset:** CICIoT2023 (CSV flow/feature extracts, 46 numerical features + `label`).
- **Splitting Strategy:** Strict leakage-free splits separating `BenignTraffic` training, known-attack validation/testing, and held-out **Unseen Attack** evaluation.
- **Progression:**
  - **Phase 1 (Baseline v0):** `IsolationForest` with static thresholding (`contamination=0.05`).
  - **Phase 2 (Single-Flow Deep Model):** `SmartHomeAE` (PyTorch Autoencoder) + validation-tuned thresholding (`FPR <= 5%`), robustness stress tests, and per-class unseen attack breakdown.
  - **Phase 3 (Temporal + Drift Mitigation):** `SmartHomeLSTMAE` (sliding window `SEQ_LEN=10`) + adaptive thresholding (`Naive EWMA` ablation vs. `Robust Adaptive Median/MAD`) + Edge/CPU streaming latency benchmark.
- **Evaluation Metrics:** Precision, Recall, F1-score, PR-AUC, ROC-AUC, False Positive Rate (FPR), inference latency (ms/sample or ms/seq), and model size (KB).

## Repository Structure
```text
smarthome-anomaly-detection-iot/
├── docs/
│   └── threat_model.md               # Threat model, assumptions, and evaluation protocol
├── figures/
│   ├── fig1_phase_comparison.png     # Phase 1 -> Phase 2 -> Phase 3 comparison
│   ├── fig2_stress_test.png          # Noise, feature drop & concept drift stress tests
│   ├── fig3_unseen_breakdown.png     # Per-class unseen attack recall breakdown
│   └── fig4_drift_ablation.png       # Static vs. Naive EWMA vs. Robust Median/MAD
├── models/
│   └── smarthome_lstm_ae.pth         # Trained SmartHomeLSTMAE weights (87.34 KB)
├── notebooks/
│   ├── 01-eda.ipynb                  # Phase 1: EDA, splits & Isolation Forest baseline
│   ├── 02-autoencoder-baseline.ipynb # Phase 2: SmartHomeAE, stress tests & unseen breakdown
│   └── 03-lstm-ae-adaptive.ipynb     # Phase 3: SmartHomeLSTMAE, adaptive thresholding & CPU latency
├── .gitignore
└── README.md
```

## Overall Benchmark Comparison (Phase 1 → Phase 2 → Phase 3)

| Phase | Model & Thresholding | Known F1 | Unseen Recall | Unseen F1 | Unseen ROC-AUC | FPR (Clean / Drift) | Model Size |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Phase 1** | `IsolationForest` (Static) | 0.5290 | 0.1904 | 0.3043 | 0.7328 | 4.89% / — | — |
| **Phase 2** | `SmartHomeAE` (Val-tuned) | 0.9951 | 0.3218 | 0.4668 | 0.7998 | 4.57% / 6.02% | **29.31 KB** |
| **Phase 3** | **`SmartHomeLSTMAE` (Static)** | **0.9992** | **0.5162** | **0.6809** | **0.9448** | **4.23% / 5.88%** | **87.34 KB** |
| **Phase 3** | `SmartHomeLSTMAE` (`Robust MAD`) | — | 0.4509* | 0.6216* | 0.9477* | — / 5.88% | 87.34 KB |

*\*Measured on `UNSEEN + Concept Drift +0.15σ`.*

## Visualizations
![Model Progression](figures/fig1_phase_comparison.png)
![Stress Test](figures/fig2_stress_test.png)
![Unseen Breakdown](figures/fig3_unseen_breakdown.png)
![Drift Ablation](figures/fig4_drift_ablation.png)

---

## Phase 1 Results: Baseline v0 (`IsolationForest`)
Model: `IsolationForest` (`n_estimators=100`, `contamination=0.05`, `random_state=42`), trained strictly on `BenignTraffic` (`129,538` samples from `train.csv`).

| Test Split | Samples | Precision | Recall | F1-score | PR-AUC | ROC-AUC | FPR | Latency (ms/sample) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Known Attacks** | 1,154,684 | 0.9967 | 0.3600 | 0.5290 | 0.9943 | 0.8913 | 4.89% | 0.00403 |
| **UNSEEN Attacks** | 49,876 | 0.7570 | 0.1904 | 0.3043 | 0.6670 | 0.7328 | 4.89% | 0.00621 |

---

## Phase 2 Results: `SmartHomeAE` (PyTorch) + Validation-Tuned Thresholding
Model: Lightweight `SmartHomeAE` (`46 -> 32 -> 16 -> 8 -> 16 -> 32 -> 46`, `29.31 KB`), trained strictly on `BenignTraffic` (`129,538` samples, 25 epochs, `29.13 s` on GPU). Optimal threshold (`0.246954`) tuned on `validation.csv` under `FPR <= 5%`.

| Test Split | Model | Precision | Recall | F1-score | PR-AUC | ROC-AUC | FPR | Latency (ms/sample) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Known Attacks** | `IsolationForest` (Phase 1) | 0.9967 | 0.3600 | 0.5290 | 0.9943 | 0.8913 | 4.89% | 0.00403 |
| **Known Attacks** | **`SmartHomeAE` (Phase 2)** | **0.9989** | **0.9914** | **0.9951** | **0.9998** | **0.9932** | **4.57%** | **0.00028** |
| **UNSEEN Attacks** | `IsolationForest` (Phase 1) | 0.7570 | 0.1904 | 0.3043 | 0.6670 | 0.7328 | 4.89% | 0.00621 |
| **UNSEEN Attacks** | **`SmartHomeAE` (Phase 2)** | **0.8494** | **0.3218** | **0.4668** | **0.7794** | **0.7998** | **4.57%** | **0.00035** |

### Stress Test Results (`SmartHomeAE`)
| Scenario | Precision | Recall | F1 | PR-AUC | FPR (%) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Clean (Known) | 0.9989 | 0.9914 | 0.9951 | 0.9998 | 4.57 |
| Clean (Unseen) | 0.8494 | 0.3218 | 0.4668 | 0.7794 | 4.57 |
| Noise σ=0.05 (Known) | 0.9989 | 0.9919 | 0.9954 | 0.9998 | 4.64 |
| Noise σ=0.1 (Known) | 0.9988 | 0.9926 | 0.9957 | 0.9998 | 4.87 |
| Noise σ=0.2 (Known) | 0.9985 | 0.9945 | 0.9965 | 0.9998 | 6.14 |
| Feature Drop 10% (Known) | 0.9984 | 0.9571 | 0.9773 | 0.9996 | 6.38 |
| Feature Drop 20% (Known) | 0.9977 | 0.9226 | 0.9587 | 0.9993 | 8.58 |
| Concept Drift +0.15σ (Known) | 0.9985 | 0.9940 | 0.9962 | 0.9997 | 6.02 |
| Concept Drift +0.15σ (Unseen) | 0.8285 | 0.3638 | 0.5056 | 0.7727 | 6.02 |

### Per-Class Unseen Attack Breakdown (`SmartHomeAE`, Threshold = `0.2470`)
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

## Phase 3 Results: `SmartHomeLSTMAE` + Adaptive Thresholding
Model: Temporal `SmartHomeLSTMAE` (`SEQ_LEN=10`, `hidden=32`, `latent=16`, **`87.34 KB`**), trained strictly on benign sequences (`10.12 s` on GPU). Static threshold = `1.054160` (95th percentile of benign validation sequences). Saved weights: `models/smarthome_lstm_ae.pth`.

| Evaluation Split & Thresholding | Precision | Recall | F1-score | PR-AUC | ROC-AUC | FPR (Benign-only) | Latency (ms/seq) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Known Attacks** (Balanced 2-Class, Static Thr) | 0.9990 | 0.9995 | 0.9992 | **1.0000** | **0.9999** | 4.23% | 0.00268 |
| **UNSEEN Attacks** (Static Thr) | 1.0000 | 0.5162 | 0.6809 | 1.0000 | 0.9448 | 4.33% | 0.00279 |
| **UNSEEN + Drift +0.15σ** (Static Thr) | 1.0000 | 0.5418 | 0.7029 | 1.0000 | 0.9477 | 5.88% | 0.00272 |
| **UNSEEN + Drift +0.15σ** (Naive EWMA) | 1.0000 | 0.0937 | 0.1714 | 1.0000 | 0.9477 | 8.38% | 0.00337 |
| **UNSEEN + Drift +0.15σ** (`Robust Median/MAD`) | **1.0000** | **0.4509** | **0.6216** | **1.0000** | **0.9477** | **5.88%** | — |

*(Note: Balanced 2-Class Known Attacks slice contains `710` pure Benign sequences and `29,289` Known Attack sequences.)*

### Edge / CPU Inference Latency Benchmark (`SmartHomeLSTMAE`)
| Runtime Environment | Batch Size | Latency (ms/seq) | Throughput |
| :--- | :---: | :---: | :---: |
| **GPU (Tesla T4)** | 512 | `0.00268` | ~373,134 seq/sec |
| **CPU (Batch)** | 256 | `0.01134` | ~88,183 seq/sec |
| **CPU (Streaming)** | 1 | `0.74828` | **~1,336 seq/sec** |

**Key Insights from Phase 3:**
- Moving from single-flow (`SmartHomeAE`) to temporal sequences (`SmartHomeLSTMAE`) boosts **Unseen Recall from `0.3218` → `0.5162`**, **Unseen F1 from `0.4668` → `0.6809`**, and **Unseen ROC-AUC from `0.7998` → `0.9448`**, while keeping model size at just **`87.34 KB`**.
- **Edge Feasibility:** On standard CPU streaming inference (`batch_size=1`), `SmartHomeLSTMAE` processes sequences in **`0.74828 ms/seq` (`~1,336 seq/sec`)**, confirming real-time viability on resource-constrained smart home gateways without GPU acceleration.
- **Threshold Poisoning Ablation:** Under `+0.15σ` concept drift, naive `EWMA` suffers severe threshold poisoning by absorbing stealthy unseen attacks into its running baseline (`Recall` collapses to `0.0937`, `FPR` rises to `8.38%`). Switching to **outlier-resistant `Robust Median/MAD`** recovers **`Recall` nearly 5× (`0.4509`, `F1 = 0.6216`)** and locks `FPR` back to **`5.88%`**.

## Status
- **Phase 1 (Completed):** Repo setup, threat model, CICIoT2023 EDA, anti-leakage splits, Baseline v0 (`IsolationForest`).
- **Phase 2 (Completed):** `SmartHomeAE` + validation-tuned thresholding, robustness stress tests, and per-class unseen attack breakdown.
- **Phase 3 (Completed):** Temporal sequence modeling (`SmartHomeLSTMAE`), balanced 2-class known attack evaluation (`PR-AUC = 1.0000`, `ROC-AUC = 0.9999`), Edge/CPU streaming latency benchmark (`~1,336 seq/sec`), adaptive thresholding ablation (`Naive EWMA` vs. `Robust Median/MAD`) under concept drift, high-DPI visualizations, and saved model weights.
