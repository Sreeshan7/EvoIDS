<div align="center">

# 🛡️ EvoIDS
**Drift-Aware Self-Evolving Intrusion Detection Framework for Non-Stationary Cloud Environments**

[![Cloud Security](https://img.shields.io/badge/Domain-Cloud_Security-1E90FF?style=for-the-badge&logo=cloudflare&logoColor=white)](#)
[![Machine Learning](https://img.shields.io/badge/AI-Machine_Learning-FF8C00?style=for-the-badge&logo=scikitlearn&logoColor=white)](#)
[![Status](https://img.shields.io/badge/Status-Research_Accepted-4CAF50?style=for-the-badge)](#)

<img src="results/health_monitor_dashboard.png" width="85%" alt="EvoIDS Health Monitor Dashboard">

<br/>

*Network intrusion detection in cloud computing faces the fundamental challenge of **concept drift**, where shifting traffic patterns, user behaviors, and new attack methodologies rapidly degrade static model performance. **EvoIDS** introduces a unified framework combining adaptive learning with open-set recognition to maintain robust operational effectiveness under temporally shifting, realistic cloud traffic conditions.*

</div>

---

## 🌟 Key Contributions

> **EvoIDS** represents a paradigm shift from static classifiers to dynamic, self-healing intrusion detection systems.

- 🕰️ **Realistic Temporal Evaluation**: Highlights the pitfalls of random train-test splitting (which overstates performance) and demonstrates the severity of model degradation (up to **64% drop** in operational performance) under realistic chronological deployments on the **CICIDS2017** dataset.
- 🧬 **Drift-Guided Self-Evolution**: Introduces a Multi-Signal Health Monitor (MSHM) using Population Stability Index (PSI) and prediction confidence to trigger adaptive retraining, successfully recovering up to **99.5% accuracy**.
- 🔍 **Multi-Detector Open-Set Recognition (MDOM)**: Fuses autoencoder reconstruction, k-NN latent-space distance, Isolation Forest, and Mahalanobis distances using CDF-rank composition to flag **99.96% of PortScan**, **91.53% of DDoS**, and **85.74% of Bot** zero-day attacks.

---

## 🏗️ System Architecture

EvoIDS is comprised of three core coordinated subsystems designed to keep the intrusion detection robust over time.

<table align="center">
  <tr>
    <td width="50%" valign="top">
      <h3>🎯 1. Supervised Classification</h3>
      At the heart of EvoIDS is a high-efficiency <b>LightGBM</b> gradient boosting classifier that distinguishes malicious network activity from legitimate traffic. Unlike static classifiers, this subsystem is fully designed to have its parameters incrementally updated or fine-tuned seamlessly.
    </td>
    <td width="50%" valign="top">
      <h3>🩺 2. Multi-Signal Health Monitor</h3>
      Monitors incoming traffic for covariate and concept drift without relying on a single metric heuristic. It integrates:
      <ul>
        <li><b>PSI</b>: Quantifies covariate drift by comparing feature distributions.</li>
        <li><b>Error Rate Tracking</b>: Identifies shifts in the ground-truth relation.</li>
        <li><b>Prediction Confidence Distribution</b>: Analyzes entropy to judge model certainty.</li>
      </ul>
    </td>
  </tr>
</table>

<div align="center">
  <h3>🛡️ 3. Multi-Detector Open-Set Module (MDOM)</h3>
  <p>A parallel processing stream identifying novel attacks by verifying flow conformity against known distributions. Uses 5 complementary detectors fused via Cumulative Distribution Function (CDF) rank aggregation to score the "unknownness" of each sample.</p>
  <img src="results/openset_zero_day_detection.png" width="75%" alt="Open Set Zero-Day Detection">
</div>

---

## 📊 Experimental Results

### 📈 Static Model Degradation vs. EvoIDS Adaptive Recovery

When evaluated chronologically, conventional static models suffer a catastrophic drop in performance. By leveraging a Replay Memory and triggering retraining only when drift thresholds are crossed, EvoIDS effectively adapts its decision boundaries.

<div align="center">
  <img src="results/static_model_drift_degradation.png" width="80%">
  <p><i>Static models exhibit a sharp F1-score and Accuracy collapse when exposed to temporally subsequent data (Concept Drift).</i></p>
  <br/>
  <img src="results/evoids_vs_static_comparison.png" width="80%">
  <p><i>EvoIDS seamlessly adapts and recovers predictive performance, showcasing an average gain of 24.7 percentage points compared to static deployments.</i></p>
</div>

<br/>

### 🔬 Out-of-Distribution Detection & Features

EvoIDS successfully maps and flags unknown inputs using Mahalanobis distance and latent-space analysis. 

<div align="center">
  <img src="results/mahalanobis_distribution.png" width="80%">
  <p><i>Mahalanobis distance separating known vs unknown classes.</i></p>
  <br/>
  <img src="results/feature_importance.png" width="80%">
  <p><i>Global Feature Importance determining attack attributes.</i></p>
</div>

<br/>

<div align="center">
  <img src="results/static_per_attack_accuracy.png" width="70%" />
  <p><i>Per-Attack Detection Rate Comparison across different threat vectors.</i></p>
</div>

---



<div align="center">
  <p>Released under the <a href="LICENSE">Standard License</a>. For full details, please refer to the research paper included in this repository.</p>
</div>
