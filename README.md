# Cloud Threat Detection Using Graph-Based Anomaly Detection

Graph-based cloud threat detection for GCP audit logs using Node2Vec embeddings, a 76D hybrid feature matrix, Isolation Forest, SHAP explainability, and a Streamlit dashboard to identify lateral movement, privilege escalation, and insider threats while reducing SIEM false positives.

## Overview

This project transforms 14,400 raw GCP audit logs into directed event-transition graphs to model how users move across cloud resources. Instead of treating logs as isolated events, the system captures structural behavior using graph representation learning and graph-theoretic features. The final pipeline combines 64D Node2Vec embeddings with 12 interpretable metrics such as Betweenness Centrality and PageRank, then applies an unsupervised Isolation Forest for anomaly detection.

## Key Features

- Graph-based modeling of cloud audit logs for lateral movement detection.
- Node2Vec embeddings to learn structural roles in cloud access graphs.
- Hybrid Feature Matrix combining embeddings with topological and system-level features.
- Isolation Forest anomaly detection for unknown and zero-day threats.
- SHAP explainability for analyst-readable root-cause analysis.
- Streamlit dashboard for interactive threat visualization and validation.

## How It Works

1. Load and preprocess GCP telemetry logs.
2. Convert user-resource activity into a directed graph.
3. Generate 64D Node2Vec embeddings from graph structure.
4. Augment embeddings with graph metrics and hardware statistics to form a 76D hybrid matrix.
5. Train Isolation Forest to isolate anomalies in feature space.
6. Tune the decision threshold using precision-recall optimization.
7. Use SHAP to explain why specific nodes were flagged.
8. Display results in a dashboard for SOC-style review.

## Results

The final testing showed a major improvement over the initial unsupervised baseline: Isolation Forest started at 0.4286 precision, but precision-recall threshold tuning raised performance to 0.7333 precision with 11 true positives, 0 false negatives, and 4 false positives; on the validation set it achieved 99.85% accuracy, 90.38% precision, 94.00% recall, and 92.16% F1-score, and after domain-based post-detection filtering, precision of the isolation forest detection increased to 0.7857, F1-score to 0.8800, and accuracy to 0.8000, with SHAP adding human-readable explanations.

## Why It Matters

Traditional SIEM tools often miss cloud threats because they analyze logs as flat events rather than connected behavior chains. This project shows that graph-based anomaly detection can better identify suspicious access patterns, reduce false positives, and provide explanations that incident responders can actually use.

## Technologies Used

- Python
- NetworkX
- Node2Vec
- scikit-learn
- Isolation Forest
- SHAP
- pandas
- NumPy
- Streamlit

## Repository Contents

- Final paper and presentation materials.
- Graph-based detection workflow and validation outputs.
- Explainability and dashboard components.

## Future Work

Future improvements include testing on more cloud providers and attack scenarios, adding temporal features such as event order and burst frequency, improving adaptive thresholding, and expanding SIEM/SOAR integration. The system can also be strengthened against adversarial and low-and-slow attacks to make it more production-ready.

## References

This project builds on established work in anomaly detection, explainable AI, and cloud security, including Isolation Forest, SHAP, and prior machine learning approaches to intrusion detection.
