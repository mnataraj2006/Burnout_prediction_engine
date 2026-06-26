# ML — Machine Learning Pipeline

## Overview

This directory contains the full ML pipeline for the Burnout Prediction Engine.

| Sub-directory | Purpose |
|---|---|
| `data/` | Staging area for raw data fed into notebooks |
| `notebooks/` | Jupyter notebooks for EDA, feature engineering, and training |
| `models/` | Serialized trained model artifacts (`.pkl`, `.joblib`) |
| `scripts/` | Production-ready Python scripts for training and evaluation |
| `shap/` | SHAP explanation outputs, plots, and summary data |
| `outputs/` | Evaluation metrics, confusion matrices, ROC curves |

---

## Planned Pipeline

```
Raw Data → Preprocessing → Feature Engineering
    → Train/Test Split → XGBoost Training
    → Evaluation (AUC, F1, Precision, Recall)
    → SHAP Explainability → Model Export
```

---

## Model Artifacts

Trained models are stored in `models/` but **excluded from Git** (see `.gitignore`).
Use the training scripts to regenerate them or download from the model registry.
