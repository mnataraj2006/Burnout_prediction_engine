# Agent 3 — Machine Learning Architect
## Burnout Prediction Engine

> **Role**: Machine Learning Architect  
> **Priority**: 🟠 P1  
> **Depends On**: Agent 1 (Solution Architect), Agent 2 (Database Architect)  
> **Blocks**: Agent 6 (BI Architect), Backend ML module

---

## Responsibilities

The ML Architect owns the **end-to-end machine learning system** design. This agent answers:
- What features will the model use and why?
- How is raw data transformed into model-ready inputs?
- How is the XGBoost model trained, tuned, and validated?
- How are predictions explained using SHAP?
- How is the model served at inference time?
- What evaluation metrics define success?

---

## Expected Outputs

### 1. Feature Engineering Specification

#### 1.1 Feature Sources (from DB schema)

| Source Table | Raw Columns | Engineered Feature |
|---|---|---|
| `employees` | `date_of_joining` | `tenure_months` (int) |
| `employees` | `employment_type` | `is_contract` (binary) |
| `work_metrics` | `hours_worked_weekly` | `avg_weekly_hours` (float) |
| `work_metrics` | `overtime_hours_weekly` | `overtime_ratio` = overtime / hours |
| `work_metrics` | `leave_days_taken`, `leave_days_entitled` | `leave_utilization_rate` (float 0-1) |
| `work_metrics` | `remote_work_days` | `remote_ratio` (float 0-1) |
| `work_metrics` | `deadlines_missed` | `deadline_miss_rate` = missed / tasks |
| `work_metrics` | `productivity_score` | `productivity_score` (float) |
| `survey_responses` | `stress_level` | `avg_stress_level` (rolling 3-period avg) |
| `survey_responses` | `job_satisfaction` | `avg_job_satisfaction` |
| `survey_responses` | `work_life_balance` | `avg_work_life_balance` |
| `survey_responses` | `manager_support` | `avg_manager_support` |
| `survey_responses` | `workload_manageability` | `avg_workload_manageability` |
| `survey_responses` | `mental_health_rating` | `avg_mental_health` |
| `survey_responses` | Multiple | `composite_wellbeing_score` (avg of all survey scores) |
| `departments` | `name` | `department_encoded` (label or target encoded) |
| `employees` | `gender` | `gender_encoded` (one-hot) |
| Derived | `work_metrics` + `survey_responses` | `survey_work_interaction` (stress × overtime_ratio) |

#### 1.2 Target Variable

| Column | Logic |
|---|---|
| `burnout_label` | Binary: `1 = burned out`, `0 = not burned out` |
| **Labeling rule** | `burnout_label = 1` if `avg_stress_level ≥ 7` AND (`leave_utilization_rate < 0.3` OR `overtime_ratio > 0.3`) |
| **Regression target** | `burnout_risk_score` (float 0-1) for probability output |

#### 1.3 Feature Vector (Final 18 Features)

```
Feature Index | Feature Name                  | Type    | Range
───────────────────────────────────────────────────────────────────
F01           | tenure_months                 | int     | 0 - 480
F02           | is_contract                   | binary  | {0, 1}
F03           | avg_weekly_hours              | float   | 0 - 80
F04           | overtime_ratio                | float   | 0 - 2.0
F05           | leave_utilization_rate        | float   | 0 - 1.0
F06           | remote_ratio                  | float   | 0 - 1.0
F07           | deadline_miss_rate            | float   | 0 - 1.0
F08           | productivity_score            | float   | 0 - 10
F09           | avg_stress_level              | float   | 1 - 10
F10           | avg_job_satisfaction          | float   | 1 - 10
F11           | avg_work_life_balance         | float   | 1 - 10
F12           | avg_manager_support           | float   | 1 - 10
F13           | avg_workload_manageability    | float   | 1 - 10
F14           | avg_mental_health             | float   | 1 - 10
F15           | composite_wellbeing_score     | float   | 1 - 10
F16           | meetings_per_week             | int     | 0 - 50
F17           | survey_work_interaction       | float   | derived
F18           | department_encoded            | int     | label-encoded
```

---

### 2. Training Pipeline Design

```
Raw Data (MySQL)
      │
      ▼
[Step 1: Data Extraction]
  - Query: employees + work_metrics + survey_responses
  - Join on employee_id, latest period
  - Output: pandas DataFrame

      │
      ▼
[Step 2: Data Cleaning]
  - Drop duplicates
  - Handle nulls:
    • productivity_score → median imputation
    • survey scores → forward-fill by employee history
    • work_metrics missing periods → 0 (no overtime = 0)
  - Remove employees with < 2 survey data points

      │
      ▼
[Step 3: Feature Engineering]
  - Compute all 18 features from spec above
  - Encode categoricals (LabelEncoder for department)
  - Derive interaction features

      │
      ▼
[Step 4: Target Labeling]
  - Apply labeling rule to generate burnout_label
  - Log class distribution — if imbalanced (>70/30), apply SMOTE

      │
      ▼
[Step 5: Train/Validation/Test Split]
  - 70% Train / 15% Validation / 15% Test
  - Stratified split to maintain class balance
  - Temporal split for time-series data (future employees → test)

      │
      ▼
[Step 6: Preprocessing Pipeline]
  - StandardScaler on continuous features (F01-F17)
  - Fit on TRAIN only, transform val/test
  - Persist scaler as scaler.pkl

      │
      ▼
[Step 7: XGBoost Training]
  - Base model with default params
  - Hyperparameter search (GridSearchCV or Optuna):
    • n_estimators: [100, 300, 500]
    • max_depth: [3, 5, 7]
    • learning_rate: [0.01, 0.05, 0.1]
    • subsample: [0.7, 0.8, 1.0]
    • colsample_bytree: [0.7, 0.8, 1.0]
    • scale_pos_weight: (neg/pos ratio for imbalance)
  - Early stopping on validation AUC (patience=20)

      │
      ▼
[Step 8: Evaluation]
  - Compute metrics on held-out test set
  - Generate confusion matrix, ROC curve, PR curve
  - Log all metrics to outputs/metrics.json

      │
      ▼
[Step 9: SHAP Analysis]
  - Compute SHAP values on test set
  - Generate global summary plot
  - Verify SHAP consistency for top 5 features

      │
      ▼
[Step 10: Model Export]
  - Save best model to ml/models/burnout_model.pkl
  - Save scaler to ml/models/scaler.pkl
  - Save feature names to ml/models/feature_names.json
  - Save model metadata to ml/models/model_metadata.json
```

---

### 3. SHAP Explainability Design

#### 3.1 Global Explainability
Used to understand the model as a whole.

| Plot | Description | Output File |
|---|---|---|
| Beeswarm Summary | Feature importance + direction for all features | `ml/shap/global_summary.png` |
| Bar Chart | Mean absolute SHAP per feature | `ml/shap/feature_importance_bar.png` |
| Feature Dependence | SHAP value vs. feature value per feature | `ml/shap/dependence_<feature>.png` |

#### 3.2 Local Explainability
Used per prediction to explain **why this employee has this risk score**.

| Plot | Description | Used By |
|---|---|---|
| Waterfall Chart | Shows contribution of each feature to this prediction | Backend API → Frontend |
| Force Plot | Interactive HTML force plot | Notebook exploration |

#### 3.3 SHAP API Response Design

When the backend serves a prediction, SHAP values are returned in this structure:

```json
{
  "risk_score": 0.78,
  "risk_label": "high",
  "shap_values": {
    "avg_stress_level": 0.23,
    "overtime_ratio": 0.18,
    "leave_utilization_rate": -0.12,
    "avg_mental_health": 0.14,
    "avg_work_life_balance": 0.09
  },
  "top_risk_factors": [
    {"feature": "avg_stress_level", "impact": 0.23, "direction": "increase"},
    {"feature": "overtime_ratio",   "impact": 0.18, "direction": "increase"}
  ],
  "base_value": 0.41
}
```

#### 3.4 SHAP Background Dataset
- Use k-means summary (100 samples) of training data as SHAP background
- Reduces computation from O(n) to O(k) at inference
- Stored as `ml/models/shap_background.pkl`

---

### 4. Evaluation Metrics

#### 4.1 Primary Metrics (Classification)

| Metric | Target | Rationale |
|---|---|---|
| **AUC-ROC** | ≥ 0.85 | Discrimination ability across all thresholds |
| **F1-Score (weighted)** | ≥ 0.80 | Balanced precision/recall for imbalanced data |
| **Precision (high-risk)** | ≥ 0.75 | Avoid false alarms that waste HR resources |
| **Recall (high-risk)** | ≥ 0.85 | Critical: must not miss burned-out employees |
| **Accuracy** | ≥ 0.82 | Overall correctness |

#### 4.2 Secondary Metrics

| Metric | Purpose |
|---|---|
| **Brier Score** | Calibration of probability outputs |
| **Log Loss** | Probability quality measure |
| **Confusion Matrix** | Visual TP/FP/TN/FN breakdown |
| **PR-AUC** | Performance under class imbalance |

#### 4.3 Model Metadata Schema

```json
{
  "model_id": "xgb_burnout_v1",
  "version": "1.0.0",
  "trained_at": "2026-06-26T12:00:00Z",
  "training_samples": 4200,
  "test_samples": 900,
  "features": 18,
  "metrics": {
    "auc_roc": 0.889,
    "f1_weighted": 0.843,
    "precision_high_risk": 0.792,
    "recall_high_risk": 0.871,
    "accuracy": 0.851
  },
  "hyperparameters": {
    "n_estimators": 300,
    "max_depth": 5,
    "learning_rate": 0.05,
    "subsample": 0.8
  },
  "class_labels": {
    "0": "not_burned_out",
    "1": "burned_out"
  }
}
```

---

### 5. Inference Service Design (for Backend Integration)

```python
# Interface the backend/app/ml/ module must implement:

class BurnoutPredictor:
    """Loads model artifact and serves predictions + SHAP explanations."""

    def load_model(self, model_path: str, scaler_path: str) -> None:
        """Load XGBoost model + scaler at application startup."""
        ...

    def predict(self, features: dict) -> PredictionResult:
        """
        Input:  Raw feature dict (18 keys)
        Output: PredictionResult(
                    risk_score: float,
                    risk_label: str,
                    shap_values: dict,
                    top_risk_factors: list,
                    base_value: float
                )
        """
        ...

    def get_feature_importance(self) -> dict:
        """Return global feature importance from the loaded model."""
        ...
```

---

### 6. Planned Notebooks

| Notebook | Purpose |
|---|---|
| `01_eda.ipynb` | Distribution plots, correlation matrix, class balance |
| `02_feature_engineering.ipynb` | Feature derivation and validation |
| `03_model_training.ipynb` | XGBoost training + hyperparameter search |
| `04_evaluation.ipynb` | Full metrics report + confusion matrix |
| `05_shap_analysis.ipynb` | Global and local SHAP visualizations |
| `06_model_versioning.ipynb` | Compare model versions, regression testing |

---

## Files Owned by This Agent

| File | Description |
|---|---|
| `docs/architecture/agent-03-ml-architect.md` | This document |
| `docs/architecture/ml-pipeline.md` | Detailed training pipeline spec |
| `docs/architecture/feature-spec.md` | Full feature engineering specification |
| `docs/architecture/shap-design.md` | SHAP explainability design |
| `ml/scripts/train.py` | (Placeholder — not yet implemented) |
| `ml/scripts/evaluate.py` | (Placeholder — not yet implemented) |
| `ml/models/model_metadata.json` | (Generated after training) |
| `backend/app/ml/__init__.py` | Inference interface definition |

---

## Dependencies

| Input | From |
|---|---|
| Table schema (employees, work_metrics, survey_responses) | Agent 2 (Database Architect) |
| Module boundary for `backend/app/ml/` | Agent 1 (Solution Architect) |

---

## Implementation Order

**Step 3** — Runs in parallel with Agent 4 (Backend Architect) after Agent 2 delivers the schema.  
Agent 6 (BI Architect) waits for the SHAP value output format to design dashboard KPIs.
