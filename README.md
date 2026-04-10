# 🛡️ AI-Powered Cybersecurity Threat Detection System

## 📌 Project Overview
This project simulates a corporate Security Operations Center (SOC) environment by utilizing Machine Learning to detect malicious network traffic in real-time. It uses a custom-built Random Forest Classifier to identify patterns of Denial of Service (DoS) and Brute Force attacks based on network telemetry data.

## 🎯 Problem Statement
Traditional rule-based firewalls fail to detect zero-day vulnerabilities. This project demonstrates how behavioral-based AI can accurately classify network flows as benign or malicious based on connection rates, packet sizes, and login failures.

## 🛠️ Tech Stack
* **Language:** Python
* **Machine Learning:** Scikit-Learn (Random Forest)
* **Data Processing:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Environment:** VS Code

## 🧠 Architecture
1. **Data Generator:** Synthesizes realistic network logs (Normal, DoS, Brute Force).
2. **AI Trainer:** Processes features and trains a Random Forest model, saving it via `joblib`.
3. **Live Simulator:** Acts as a real-time Intrusion Detection System (IDS), ingesting streaming packets and generating alerts.

## 🚀 How to Run Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/AI-Cyber-Threat-Detection.git](https://github.com/YOUR_USERNAME/AI-Cyber-Threat-Detection.git)
