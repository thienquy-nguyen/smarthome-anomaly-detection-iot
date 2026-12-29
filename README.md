# Context-Aware Network and Telemetry Anomaly Detection for Smart Homes

Research project investigating lightweight, reproducible anomaly detection for Smart Home IoT network traffic under **unseen (zero-day) attacks** and **concept drift**.

## Motivation
Smart Home ecosystems rely heavily on interconnected devices such as IP cameras, smart locks, and voice assistants. Traditional signature-based or static anomaly detectors often struggle with:
1. High **False Positive Rates (FPR)** during benign behavioral shifts (e.g., firmware updates, video streaming).
2. Poor generalization to **unseen attack families** not present during training.
3. Computational constraints on local home gateways / edge devices.

## Methodology Overview
- **Dataset:** CICIoT2023 (CSV flow/feature extracts).
- **Splitting Strategy:** Strict leakage-free splits separating `BenignTraffic` training, known-attack validation/testing, and held-out **Unseen Attack** evaluation.
- **Baselines:** Isolation Forest, One-Class SVM.
- **Proposed Approach:** Reconstruction-based anomaly detection (Autoencoder / LSTM-AE) with adaptive thresholding.
- **Evaluation Metrics:** Precision, Recall, F1-score, PR-AUC, False Positive Rate (FPR), inference latency (ms/sample), and model size.

## Repository Structure
```text
smarthome-anomaly-detection-iot/
├── configs/            # Experiment configs (random seeds, hyperparameters)
├── data/               # Local datasets only (excluded via .gitignore)
├── docs/
│   └── threat_model.md # Threat model, assumptions, and evaluation protocol
├── notebooks/          # EDA and quick prototyping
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

## Status
- **Phase 1 (Completed):** Repository setup, threat model, CICIoT2023 EDA, anti-leakage splits, and Baseline v0 (`IsolationForest`).
- **Next:** Phase 2 — Autoencoder / LSTM-AE model with validation-tuned adaptive thresholding.
