# Fraud Detection AI Project

## Overview

This project demonstrates:

1. Classical ML Fraud Detection
2. Deep Learning Anomaly Detection
3. LLM Embedding-Based Fraud Detection
4. Hybrid AI Fraud Intelligence Systems

---

## Project Structure

fraud_detection_ai_project/
│
├── data/
│   └── sample.csv
│
├── notebooks/
│   └── final_hybrid_fraud_detection_llm_ml.ipynb
│
├── src/
├── reports/
├── models/
│
├── requirements.txt
└── README.md

---

## Setup

### 1. Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate
```

Windows:

```bash
venv\Scripts\activate
```

---

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 3. Start Jupyter

```bash
jupyter notebook
```

Open:

```text
notebooks/final_hybrid_fraud_detection_llm_ml.ipynb
```

---

## Models Included

### Classical ML
- Logistic Regression
- Decision Tree
- Random Forest
- KNN
- XGBoost

### Deep Learning
- Autoencoder

### LLM Embeddings
- Sentence Transformers
- Embedding + XGBoost Pipeline

### Hybrid AI System
- XGBoost + Autoencoder + Embeddings

---

## Recommended Production Stack

| Layer | Recommendation |
|---|---|
| Core Fraud Prediction | XGBoost |
| Anomaly Detection | Autoencoder |
| Semantic Intelligence | LLM Embeddings |
| Explainability | LLM Reasoning |
| API Layer | FastAPI |
| Monitoring | MLflow + EvidentlyAI |

---

## Notes

- Replace sample.csv with your full 30k dataset for better results.
- LLM embeddings are demonstrated using synthetic textual transaction conversion.
- Best real-world systems combine ML + DL + LLM reasoning.