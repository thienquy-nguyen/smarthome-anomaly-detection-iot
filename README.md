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
