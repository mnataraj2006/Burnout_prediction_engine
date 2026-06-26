# Dataset — Burnout Prediction Engine

## Overview

This directory manages all datasets used in the Burnout Prediction Engine.

| Sub-directory | Purpose |
|---|---|
| `raw/` | Original, unmodified source data files — **never edit these** |
| `processed/` | Cleaned, transformed, and feature-engineered datasets |
| `synthetic/` | Synthetically generated data for testing and demos |

---

## Data Sources

> Data sources will be documented here as they are integrated.

Expected features include:
- Employee demographics (age, tenure, department)
- Work metrics (hours worked, overtime, leave days)
- Survey responses (stress levels, job satisfaction)
- Performance indicators (productivity scores, absenteeism)

---

## ⚠️ Data Privacy

All real employee data must be **anonymized** before being committed.  
Raw files containing PII are excluded from Git via `.gitignore`.
