# Multimodal Flow Correlation on Tor using Hybrid RNN-SSM for Early Traffic Analysis

> Major Project | B.Tech CSE | MNIT Jaipur

## 📌 Overview
This project proposes a novel **Hybrid RNN-SSM based multimodal deep learning framework** for performing **early-stage flow correlation attacks on the Tor network** using encrypted traffic metadata.

The system correlates ingress and egress Tor flows using only a **small number of packets (10–90 packets)**, enabling efficient and near real-time traffic analysis while maintaining linear-time computational complexity.

The framework combines:
- Bidirectional LSTM (Bi-LSTM)
- State Space Models (SSM)
- Multimodal feature extraction
- Metric learning
- Domain-adversarial training

---

## 🎯 Objectives
- Perform Tor flow correlation using very few packets
- Build an efficient linear-time sequential model
- Improve robustness against jitter and circuit variability
- Learn strong flow embeddings using multimodal traffic features
- Compare performance with existing state-of-the-art approaches

---

## 🧠 Proposed Architecture

### Hybrid RNN-SSM Encoder
The proposed encoder combines:
- **Bi-LSTM** for capturing short-term and bidirectional temporal dependencies
- **State Space Model (SSM)** for efficient long-range sequence modeling

Both outputs are fused into a shared latent embedding space for correlation learning.

---

## 📊 Multimodal Feature Extraction
The framework extracts five complementary modalities from Tor traffic:

### 1. Raw Packet Sequence (SEQ)
Per-packet features:
- Inter-arrival Time (IAT)
- Packet Size
- Packet Direction

### 2. Traffic Aggregation Matrix (TAM)
Temporal traffic aggregation using 100 ms bins.

### 3. Continuous Wavelet Transform (CWT)
Captures multi-scale time-frequency patterns.

### 4. Statistical Features
Includes:
- Mean and variance of IAT
- Packet size statistics
- Entropy
- Burst count
- Total bytes
- Upstream packet ratio

### 5. Frequency Domain Features
FFT-based spectral analysis:
- Band power
- Spectral centroid
- Spectral rolloff

---

## 🏗️ Model Components
- Weight-shared multimodal encoder
- Correlation prediction head
- Triplet metric learning head
- Domain-adversarial head using GRL

---

## 📚 Dataset
The project uses the **DeepCoFFEA (DCF)** dataset:
- 42,489 refined Tor flow pairs
- Multiple Tor circuit batches
- Alexa Top 20,000 websites
- 80:20 train-test split

---

## ⚙️ Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- SciPy
- Pandas
- Scikit-learn
- Matplotlib

---

## 🔬 Experimental Evaluation

### Packet Budget Analysis
Experiments were conducted using:
- 10 packets
- 30 packets
- 60 packets
- 70 packets
- 90 packets

### Threshold Sensitivity Analysis
Different thresholds were evaluated to study:
- Accuracy
- True Positive Rate (TPR)
- False Positive Rate (FPR)

---

## 📈 Key Contributions
- First use of **State Space Models (SSM)** for Tor flow correlation
- Novel **Hybrid RNN-SSM** architecture
- Five-modality multimodal traffic representation
- Early-stage traffic correlation using as few as **10 packets**
- Linear-time sequential processing

---

## 📊 Comparison with Existing Methods

| Method | Architecture | Minimum Packets |
|---|---|---|
| DeepCorr | CNN | ~900 |
| DeepCoFFEA | CNN + Triplet | ~1000 |
| Early-MFC | CNN + LSTM | 200 |
| ESPRESSO | CNN + Transformer | ~500 |
| HYDRA | CNN + Transformer | ~50 |
| **Proposed Model** | **Bi-LSTM + SSM** | **10** |

---

## 🚀 Future Scope
- Integration with advanced SSM architectures like:
  - S4
  - Mamba
- Evaluation against defended Tor traffic:
  - Obfs4
  - WTF-PAD
  - FRONT
- Federated privacy-preserving training
- Real-world deployment optimization

---

## 👨‍💻 Authors

### Rakesh Kumar
B.Tech CSE  
MNIT Jaipur

### Om Prakash
B.Tech CSE  
MNIT Jaipur

### Supervisor
Dr. Pilli Emmanuel Shubhakar

---

## 📖 References
- DeepCoFFEA – IEEE S&P 2022
- DeepCorr – ACM CCS 2018
- Early-MFC – arXiv 2025
- ESPRESSO – APNet 2024
- HYDRA – IEEE TIFS 2025
- S4 State Space Models – ICLR 2022

---

## ⭐ Repository Purpose
This repository is created as a **Major Project submission** for the Department of Computer Science and Engineering at MNIT Jaipur.
