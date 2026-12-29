# Context-Aware Network and Telemetry Anomaly Detection for Smart Homes

Research project investigating lightweight, reproducible anomaly detection for Smart Home IoT network traffic under **unseen (zero-day) attacks** and **concept drift**.

## Motivation
Smart Home ecosystems rely heavily on interconnected devices such as IP cameras, smart locks, and voice assistants. Traditional signature-based or static anomaly detectors often struggle with:
1. High **False Positive Rates (FPR)** during benign behavioral shifts (e.g., firmware updates, video streaming).
2. Poor generalization to **unseen attack families** not present during training.
3. Computational constraints on local home gateways / edge devices.

## Methodology Overview
- **Dataset:** CICIoT2023 (CSV flow/feature extracts, 46 numerical features + `label`).
- **Splitting Strategy:** Strict leakage-free splits separating `BenignTraffic` training, known-attack validation/testing, and held-out **Unseen Attack** evaluation.
- **Baselines:** Isolation Forest (`Phase 1`).
- **Proposed Approach:** Reconstruction-based deep anomaly detection (`SmartHomeAE` in PyTorch, `Phase 2`) with validation-tuned thresholding.
- **Evaluation Metrics:** Precision, Recall, F1-score, PR-AUC, ROC-AUC, False Positive Rate (FPR), inference latency (ms/sample), and model size.

## Repository Structure
```text
smarthome-anomaly-detection-iot/
├── configs/            # Experiment configs (random seeds, hyperparameters)
├── data/               # Local datasets only (excluded via .gitignore)
├── docs/
│   └── threat_model.md # Threat model, assumptions, and evaluation protocol
├── notebooks/          # EDA and prototyping (01_eda.ipynb, 02_autoencoder_baseline.ipynb)
├── src/
│   ├── data_prep.py    # Chunked CSV loading, cleaning, Parquet conversion
│   ├── features.py     # Windowed feature engineering & scaling
│   ├── splits.py       # Train / Val / Test / Unseen Attack splits
│   └── evaluate.py     # Metrics, PR curves, latency benchmarking
└── README.md
```

## Baseline v0 Results (Phase 1)
Model: `IsolationForest` (`n_estimators=100`, `contamination=0.05`, `random_state=42`), trained strictly on `BenignTraffic` (`129,538` samples from `train.csv`).

| Test Split | Samples | Precision | Recall | F1-score | PR-AUC | ROC-AUC | FPR | Latency (ms/sample) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Known Attacks** | 1,154,684 | 0.9967 | 0.3600 | 0.5290 | 0.9943 | 0.8913 | 4.89% | 0.00403 |
| **UNSEEN Attacks** | 49,876 | 0.7570 | 0.1904 | 0.3043 | 0.6670 | 0.7328 | 4.89% | 0.00621 |

**Key Observations:**
- Static thresholding (`contamination=0.05`) forces a fixed ~4.89% FPR, resulting in low recall despite strong ranking (`PR-AUC = 0.9943` on known attacks).
- Performance degrades significantly on unseen attack families (`MITM`, `DNS_Spoofing`, `Recon-*`, malware/web attacks), motivating reconstruction-based deep models with adaptive thresholding in Phase 2.

## Phase 2 Results: SmartHomeAE (PyTorch) + Validation-Tuned Thresholding
Model: Lightweight `SmartHomeAE` (`46 -> 32 -> 16 -> 8 -> 16 -> 32 -> 46`, `29.31 KB`), trained strictly on `BenignTraffic` (`129,538` samples, 25 epochs, `29.13 s` on GPU). Optimal threshold (`0.246954`) tuned on `validation.csv` under the constraint `FPR <= 5%`.

| Test Split | Model | Precision | Recall | F1-score | PR-AUC | ROC-AUC | FPR | Latency (ms/sample) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Known Attacks** | `IsolationForest` (Phase 1) | 0.9967 | 0.3600 | 0.5290 | 0.9943 | 0.8913 | 4.89% | 0.00403 |
| **Known Attacks** | **`SmartHomeAE` (Phase 2)** | **0.9989** | **0.9914** | **0.9951** | **0.9998** | **0.9932** | **4.57%** | **0.00028** |
| **UNSEEN Attacks** | `IsolationForest` (Phase 1) | 0.7570 | 0.1904 | 0.3043 | 0.6670 | 0.7328 | 4.89% | 0.00621 |
| **UNSEEN Attacks** | **`SmartHomeAE` (Phase 2)** | **0.8494** | **0.3218** | **0.4668** | **0.7794** | **0.7998** | **4.57%** | **0.00035** |

**Key Improvements (Phase 2 vs. Phase 1):**
- **Known Attacks:** Recall jumped from `0.3600` to **`0.9914`** (+63.14 pp) and F1 from `0.5290` to **`0.9951`**, while FPR dropped from `4.89%` to **`4.57%`**.
- **Unseen Attacks:** PR-AUC improved from `0.6670` to **`0.7794`** (+11.24 pp) and F1 from `0.3043` to **`0.4668`** (+16.25 pp).
- **Edge Readiness:** Model size is **`29.31 KB`** with **`0.00028 ms/sample`** inference latency on GPU.

## Stress Test Results (`SmartHomeAE`)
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

## Per-Class Unseen Attack Breakdown (Threshold = `0.2470`)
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

**Key Insights:**
- `SmartHomeAE` preserves near-perfect ranking (`PR-AUC >= 0.9993`) under noise and up to 20% feature drop, but **FPR rises from 4.57% to 8.58%** under packet loss and **6.02%** under `+0.15σ` concept drift.
- In unseen attacks, a sharp gap between **Mean MSE** (e.g., `144.40` on `Recon-HostDiscovery`, `127.34` on `Recon-PortScan`) and **Median MSE** (`0.08–0.22`, below threshold `0.2470`) reveals that most stealthy flows resemble benign traffic individually—motivating temporal sequence modeling (`LSTM-AE`) and windowed features in Phase 3.

## Status
- **Phase 1 (Completed):** Repo setup, threat model, CICIoT2023 EDA, anti-leakage splits, Baseline v0 (`IsolationForest`).
- **Phase 2 (Completed):** `SmartHomeAE` + validation-tuned thresholding, robustness stress tests, and per-class unseen attack breakdown.
- **Next:** Phase 3 — Temporal sequence modeling (`LSTM-AE`) and adaptive online thresholding for concept drift mitigation.
