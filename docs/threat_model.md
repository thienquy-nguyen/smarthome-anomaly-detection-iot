# Threat Model & Evaluation Protocol
 
## 1. System Scope & Protected Assets
The target environment is a residential Smart Home network connected through a local gateway/router. Primary assets include:
- **Privacy-sensitive devices:** Indoor IP cameras, voice assistants / smart hubs.
- **Safety-critical devices:** Smart door locks, alarm/access-control nodes.
- **Network infrastructure:** Local home gateway mediating internal LAN and external WAN traffic.
 
## 2. Threat Categories
To align with real-world Smart Home risks, anomalous behaviors are mapped into three core classes:
1. **Exfiltration & Privacy Leakage:** Unusual outbound traffic volume, frequency, or destination anomalies originating from cameras or smart hubs.
2. **Reconnaissance, Spoofing & MITM:** Port scanning, ARP/DNS spoofing, and interception attempts targeting local devices or control commands.
3. **Volumetric / Botnet / DoS Attacks:** Flooding attacks (SYN/UDP/ICMP/HTTP) and botnet command-and-control activity designed to degrade or hijack device availability.
 
## 3. Attacker Assumptions
- The attacker may operate externally (via compromised cloud/apps or botnets) or locally within the LAN (via a single compromised IoT device).
- The defender monitors aggregated network traffic/telemetry at the **home gateway** without decrypting end-to-end encrypted payloads (privacy-preserving monitoring).
 
## 4. Anti-Leakage & Evaluation Rules
To ensure results reflect realistic deployment conditions:
- **No Global Scaling:** Feature scalers (`StandardScaler`, etc.) are fitted strictly on the **training set** (`BenignTraffic` only for semi-supervised/unsupervised runs).
- **Identifier Removal:** Static identifiers (raw IPs, row indices, absolute timestamps) are dropped so models learn behavioral patterns rather than memorizing artifacts.
- **Unseen Attack Holdout:** At least one attack family is completely excluded from training and validation and reserved strictly for out-of-distribution testing.
- **Operational Constraints:** Beyond F1 and PR-AUC, report the **False Positive Rate (FPR)**. **Inference latency** on edge hardware is left to future work.
 
## 5. Current Evaluation Coverage
The Exfiltration & Privacy Leakage category is not yet evaluated.
 
