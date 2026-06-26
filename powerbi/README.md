# Power BI — Business Intelligence Dashboards

## Overview

This directory contains Power BI assets for the Burnout Prediction Engine.

| Sub-directory | Purpose |
|---|---|
| `dashboards/` | `.pbix` Power BI Desktop project files |
| `exports/` | Exported static reports (PDF, PNG) for sharing |

---

## Planned Dashboards

1. **Executive Overview** — Organization-wide burnout risk heatmap
2. **Department Drill-Down** — Risk breakdown by team and manager
3. **Individual Risk Profile** — Per-employee SHAP feature attribution
4. **Trend Analysis** — Risk score trends over time
5. **Intervention Tracker** — Outcome tracking after HR interventions

---

## Data Connection

Power BI connects to the MySQL database via:
- **Direct Query** mode for real-time data
- **Import** mode for historical analysis

Connection strings and credentials are stored in the Power BI workspace settings (not committed to Git).
