# 🛡️ AI-Driven Network Telemetry & Intrusion Detection System

A lightweight, machine-learning-powered Intrusion Detection System (IDS) that monitors live network traffic and flags anomalous packets in real time.

Instead of signature-based detection, it uses an **Isolation Forest** model over packet telemetry — size, protocol, and TTL — to spot statistical outliers that don't match baseline traffic behaviour.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Scapy](https://img.shields.io/badge/Scapy-packet%20capture-0e7490?style=for-the-badge) ![scikit-learn](https://img.shields.io/badge/scikit--learn-Isolation%20Forest-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

![AI IDS terminal output](assets/terminal.svg)

## How it works

```
Live traffic ──► Scapy sniffing ──► Feature extraction ──► Isolation Forest ──► Alert
                                      (size, protocol, TTL)   (trained on baseline)
```

```mermaid
flowchart LR
    A[Live network traffic] --> B[Scapy packet capture]
    B --> C[Feature extraction<br/>size · protocol · TTL]
    C --> D{Isolation Forest<br/>baseline model}
    D -->|normal| E[Pass]
    D -->|anomaly| F[Alert with src/dst IP]
```

1. **Baseline training** — the model is fitted on synthetic normal-traffic telemetry (`[packet size, protocol, TTL]` samples) with `contamination=0.05`.
2. **Packet capture** — Scapy sniffs live IP traffic on the interface (`store=False`, nothing is saved).
3. **Feature extraction** — each packet is reduced to `[length, protocol (6=TCP, 17=UDP), TTL]`.
4. **Prediction** — the Isolation Forest returns `1` (normal) or `-1` (anomaly).
5. **Alerting** — anomalies are logged with source/destination IP, size, protocol, and TTL.

## Tech stack

- **Language:** Python 3.10+
- **Packet capture:** Scapy
- **Machine learning:** scikit-learn (Isolation Forest), NumPy, Pandas

## Installation & usage

```bash
git clone https://github.com/SaahilManjunath/ai-network-ids.git
cd ai-network-ids
pip install -r requirements.txt
sudo python3 ids_engine.py
```

Packet sniffing needs elevated privileges, hence `sudo` (or run as administrator on Windows with Npcap installed).

## Sample output

```
2026-11-18 14:02:11,204 - [AI-IDS] - Training ML model on baseline network telemetry...
2026-11-18 14:02:11,318 - [AI-IDS] - Model training complete. Listening for anomalies...
2026-11-18 14:02:47,902 - [AI-IDS] - 🚨 ANOMALY DETECTED | Src: 192.168.1.42 -> Dst: 10.0.0.7 | Size: 8192B | Proto: 6 | TTL: 23
```

## Limitations

- Baseline is synthetic — real deployments should train on captured normal traffic from the target network.
- Only three features are used; payload inspection and flow-level features (duration, byte rates, flag counts) would improve detection.
- No alert persistence yet — anomalies are logged to the terminal only.
- Expect false positives on unusual-but-legitimate traffic; `contamination` controls sensitivity.

## Roadmap

- [ ] Train baseline from a captured PCAP of normal traffic
- [ ] Flow-level features and protocol-specific models
- [ ] Alert logging to file / JSON for SIEM ingestion
- [ ] Simple dashboard for live anomaly counts

## License

MIT — see [LICENSE](LICENSE).
