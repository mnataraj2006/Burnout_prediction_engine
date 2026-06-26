# Agent 6 — Business Intelligence Architect
## Burnout Prediction Engine

> **Role**: Business Intelligence Architect  
> **Priority**: 🟡 P2  
> **Depends On**: Agent 2 (Database Architect), Agent 3 (ML Architect)  
> **Blocks**: None (terminal agent)

---

## Responsibilities

The BI Architect owns the **Power BI analytics layer** design. This agent answers:
- What dashboards do executives and HR teams need?
- What KPIs measure burnout risk at org, department, and individual levels?
- How is the MySQL database connected to Power BI?
- What DAX measures are needed to calculate each KPI?
- What drill-through paths exist between dashboards?

---

## Expected Outputs

### 1. Dashboard Inventory

| Dashboard | Audience | Refresh Rate | Description |
|---|---|---|---|
| `01_executive_overview.pbix` | C-suite, CHRO | Daily | High-level burnout risk summary |
| `02_hr_department_analysis.pbix` | HR Managers | Daily | Department-level breakdown |
| `03_individual_risk_profile.pbix` | HR + Team Leads | On-demand | Per-employee risk detail |
| `04_trend_analysis.pbix` | HR Analytics | Weekly | Risk score trends over time |
| `05_intervention_tracker.pbix` | HR Managers | Real-time | Intervention pipeline status |

---

### 2. KPI Definitions

#### 2.1 Organization-Level KPIs

| KPI | Definition | Target | Alert Threshold |
|---|---|---|---|
| **Overall Burnout Rate** | % employees with risk_label IN ('high', 'critical') | < 15% | > 20% |
| **Critical Risk Count** | COUNT of employees where risk_label = 'critical' | 0 | > 5 |
| **Average Risk Score** | AVG(risk_score) across all latest predictions | < 0.5 | > 0.65 |
| **Risk Score MoM Change** | (Current month avg - Prior month avg) / Prior month avg | Negative | > +10% |
| **Intervention Coverage** | % of high+critical employees with an active intervention | > 80% | < 60% |
| **Survey Participation Rate** | % employees who completed survey in current period | > 90% | < 70% |
| **Leave Utilization Rate** | AVG(leave_days_taken / leave_days_entitled) | > 60% | < 40% |

#### 2.2 Department-Level KPIs

| KPI | Definition |
|---|---|
| **Dept. Burnout Rate** | % high+critical in each department |
| **Dept. Avg Risk Score** | AVG risk_score per department |
| **Dept. Avg Stress Level** | AVG avg_stress_level from latest survey per dept |
| **Dept. Avg Overtime Ratio** | AVG overtime_ratio from work_metrics per dept |
| **High Risk Headcount by Dept** | COUNT of high+critical per department |

#### 2.3 Individual-Level KPIs

| KPI | Definition |
|---|---|
| **Latest Risk Score** | Most recent prediction.risk_score |
| **Risk Score Delta** | Latest score - previous score |
| **Risk Trend (3 periods)** | Direction: Improving / Stable / Deteriorating |
| **Top Contributing Factor** | SHAP value with highest absolute impact |
| **Days Since Last Prediction** | TODAY() - latest prediction.created_at |
| **Intervention Status** | Latest intervention.status for this employee |

---

### 3. Power BI Data Model

#### Tables in Power BI Dataset

```
Dim_Employee        ← employees + users JOIN
Dim_Department      ← departments
Dim_Date            ← Date table (generated in Power BI)
Fact_Predictions    ← predictions table
Fact_WorkMetrics    ← work_metrics table
Fact_SurveyResponses ← survey_responses table
Fact_Interventions  ← interventions table
```

#### Relationships

```
Dim_Employee[id]        ──1──<M── Fact_Predictions[employee_id]
Dim_Employee[id]        ──1──<M── Fact_WorkMetrics[employee_id]
Dim_Employee[id]        ──1──<M── Fact_SurveyResponses[employee_id]
Dim_Employee[id]        ──1──<M── Fact_Interventions[employee_id]
Dim_Department[id]      ──1──<M── Dim_Employee[department_id]
Dim_Date[Date]          ──1──<M── Fact_Predictions[created_at]
Dim_Date[Date]          ──1──<M── Fact_WorkMetrics[period_start]
Fact_Predictions[id]    ──1──<M── Fact_Interventions[prediction_id]
```

---

### 4. DAX Measures Library

#### 4.1 Core Risk Measures

```dax
-- Total Employees
Total Employees =
COUNTROWS(Dim_Employee)

-- High Risk Employee Count
High Risk Count =
CALCULATE(
    COUNTROWS(Fact_Predictions),
    Fact_Predictions[risk_label] IN {"high", "critical"},
    Fact_Predictions[created_at] = MAXX(
        FILTER(Fact_Predictions, Fact_Predictions[employee_id] = EARLIER(Fact_Predictions[employee_id])),
        Fact_Predictions[created_at]
    )
)

-- Burnout Rate %
Burnout Rate =
DIVIDE(
    [High Risk Count],
    [Total Employees],
    0
)

-- Average Risk Score (Latest Prediction per Employee)
Avg Risk Score =
AVERAGEX(
    VALUES(Dim_Employee[id]),
    CALCULATE(
        LASTNONBLANKVALUE(Fact_Predictions[created_at], AVERAGE(Fact_Predictions[risk_score]))
    )
)

-- Critical Risk Count
Critical Risk Count =
CALCULATE(
    COUNTROWS(Fact_Predictions),
    Fact_Predictions[risk_label] = "critical"
)
```

#### 4.2 Time Intelligence Measures

```dax
-- Risk Score Month-over-Month Change
Risk MoM Change =
VAR CurrentMonthScore = [Avg Risk Score]
VAR PriorMonthScore =
    CALCULATE(
        [Avg Risk Score],
        DATEADD(Dim_Date[Date], -1, MONTH)
    )
RETURN
    DIVIDE(CurrentMonthScore - PriorMonthScore, PriorMonthScore, BLANK())

-- Rolling 3-Month Average Risk Score
Avg Risk Score 3M =
AVERAGEX(
    DATESINPERIOD(Dim_Date[Date], LASTDATE(Dim_Date[Date]), -3, MONTH),
    [Avg Risk Score]
)

-- YTD High Risk Predictions
High Risk YTD =
CALCULATE(
    [High Risk Count],
    DATESYTD(Dim_Date[Date])
)

-- Risk Score Trend Direction
Risk Trend Direction =
VAR CurrentScore = [Avg Risk Score]
VAR PriorScore =
    CALCULATE([Avg Risk Score], DATEADD(Dim_Date[Date], -1, MONTH))
RETURN
    SWITCH(
        TRUE(),
        CurrentScore < PriorScore - 0.02, "📉 Improving",
        CurrentScore > PriorScore + 0.02, "📈 Deteriorating",
        "➡️ Stable"
    )
```

#### 4.3 Department Measures

```dax
-- Dept. Burnout Rate
Dept Burnout Rate =
CALCULATE(
    [Burnout Rate],
    ALLEXCEPT(Dim_Employee, Dim_Department[name])
)

-- Highest Risk Department
Highest Risk Dept =
TOPN(1, VALUES(Dim_Department[name]), [Dept Burnout Rate], DESC)

-- Dept Avg Stress Level
Dept Avg Stress =
AVERAGE(Fact_SurveyResponses[stress_level])

-- Dept Avg Overtime Ratio
Dept Avg Overtime Ratio =
AVERAGE(Fact_WorkMetrics[overtime_ratio])
```

#### 4.4 Intervention Measures

```dax
-- Active Interventions
Active Interventions =
CALCULATE(
    COUNTROWS(Fact_Interventions),
    Fact_Interventions[status] IN {"planned", "in_progress"}
)

-- Intervention Coverage Rate
Intervention Coverage =
DIVIDE(
    CALCULATE(
        COUNTROWS(Fact_Interventions),
        Fact_Interventions[status] IN {"planned", "in_progress"}
    ),
    [High Risk Count],
    0
)

-- Avg Days to Intervention
Avg Days to Intervention =
AVERAGEX(
    Fact_Interventions,
    DATEDIFF(
        RELATED(Fact_Predictions[created_at]),
        Fact_Interventions[created_at],
        DAY
    )
)

-- Completed Interventions Success Rate
Intervention Success Rate =
DIVIDE(
    CALCULATE(
        COUNTROWS(Fact_Interventions),
        Fact_Interventions[status] = "completed",
        Fact_Interventions[outcome_rating] >= 4
    ),
    CALCULATE(
        COUNTROWS(Fact_Interventions),
        Fact_Interventions[status] = "completed"
    ),
    0
)
```

#### 4.5 Survey & Wellbeing Measures

```dax
-- Org Avg Wellbeing Score
Avg Wellbeing Score =
AVERAGEX(
    Fact_SurveyResponses,
    (
        Fact_SurveyResponses[stress_level] * -1 +     -- inverted: high stress = bad
        Fact_SurveyResponses[job_satisfaction] +
        Fact_SurveyResponses[work_life_balance] +
        Fact_SurveyResponses[manager_support] +
        Fact_SurveyResponses[mental_health_rating]
    ) / 5
)

-- Survey Participation Rate
Survey Participation Rate =
DIVIDE(
    CALCULATE(
        DISTINCTCOUNT(Fact_SurveyResponses[employee_id]),
        Fact_SurveyResponses[survey_date] >= DATE(YEAR(TODAY()), MONTH(TODAY()), 1)
    ),
    [Total Employees],
    0
)

-- Avg Leave Utilization
Avg Leave Utilization =
AVERAGE(Fact_WorkMetrics[leave_utilization_rate])
```

---

### 5. Dashboard Design Specifications

#### Dashboard 01 — Executive Overview

| Visual | Type | Data | Position |
|---|---|---|---|
| Burnout Rate | KPI card + gauge | `[Burnout Rate]` | Top-left |
| Critical Risk Count | KPI card | `[Critical Risk Count]` | Top-center |
| Avg Risk Score | KPI card | `[Avg Risk Score]` | Top-right |
| Risk Distribution | Donut chart | risk_label counts | Center-left |
| Dept Risk Heatmap | Matrix visual | Dept × risk_label | Center |
| Risk MoM Trend | Line chart | `[Risk MoM Change]` over 12M | Bottom |
| Top 5 At-Risk Dept | Bar chart | `[Dept Burnout Rate]` | Right |
| Active Interventions | KPI card | `[Active Interventions]` | Top-far-right |

#### Dashboard 02 — HR Department Analysis

| Visual | Type | Description |
|---|---|---|
| Department Slicer | Slicer | Filter all visuals by dept |
| Dept Burnout Rate | Gauge | 0-100% gauge |
| Dept Avg Stress | KPI | vs. org average |
| Employee Risk Table | Table | ID, Name, Risk Score, Label, Last Survey |
| Stress vs Overtime | Scatter plot | stress_level vs overtime_ratio per employee |
| Leave Utilization | Bar chart | dept avg vs. org avg |

#### Dashboard 03 — Individual Risk Profile

| Visual | Type | Description |
|---|---|---|
| Employee Slicer | Search slicer | Select employee by name/code |
| Risk Score History | Line chart | risk_score over time |
| Latest SHAP Breakdown | Horizontal bar | Top features from JSON |
| Survey Trend | Multi-line chart | All 10 survey dimensions over time |
| Intervention Timeline | Gantt-style table | All interventions with status |

#### Dashboard 04 — Trend Analysis

| Visual | Type | Description |
|---|---|---|
| Risk Score Trend 12M | Area chart | Org avg risk_score by month |
| High Risk % Trend | Line chart | % high+critical over time |
| Survey Score Trends | Multi-line | wellbeing, stress, satisfaction over time |
| Prediction Volume | Column chart | Predictions run per month |
| Risk Trend by Dept | Small multiples | One mini-chart per department |

#### Dashboard 05 — Intervention Tracker

| Visual | Type | Description |
|---|---|---|
| Pipeline Status | Stacked bar | planned / in_progress / completed counts |
| Intervention Coverage | Gauge | % high-risk employees with intervention |
| Avg Days to Intervene | KPI | Target: < 5 days |
| Outcome Rating Avg | KPI | Target: > 4/5 |
| Intervention Table | Table | All active interventions + owner + due date |
| Success Rate Trend | Line chart | Monthly outcome rating trend |

---

### 6. MySQL Connection Configuration

| Setting | Value |
|---|---|
| Connection Type | DirectQuery (real-time) or Import (scheduled) |
| Server | `localhost:3306` (dev) / Render MySQL host (prod) |
| Database | `burnout_db` |
| Username | Read-only MySQL user: `powerbi_readonly` |
| Authentication | MySQL Username + Password |
| Refresh Schedule | Daily at 06:00 UTC |
| Privacy Level | Organizational |

**Read-only user setup:**
```sql
CREATE USER 'powerbi_readonly'@'%' IDENTIFIED BY '<strong_password>';
GRANT SELECT ON burnout_db.* TO 'powerbi_readonly'@'%';
FLUSH PRIVILEGES;
```

---

### 7. Row-Level Security (RLS) Design

| Role | Filter Rule |
|---|---|
| `HR Manager` | Dim_Employee[department_id] = [UserDepartmentId] |
| `Executive` | No filter (sees all data) |
| `Team Lead` | Dim_Employee[manager_id] = [CurrentUserId] |

RLS is configured in Power BI Desktop under **Modeling → Manage Roles**.

---

## Files Owned by This Agent

| File | Description |
|---|---|
| `docs/architecture/agent-06-bi-architect.md` | This document |
| `docs/architecture/dashboard-spec.md` | Detailed dashboard layout specs |
| `docs/architecture/kpi-definitions.md` | Full KPI catalog with formulas |
| `docs/architecture/dax-measures.md` | Complete DAX measure library |
| `powerbi/dashboards/` | .pbix files (to be built in Power BI Desktop) |
| `powerbi/exports/` | Exported PDF/PNG reports |

---

## Dependencies

| Input | From |
|---|---|
| Full MySQL schema (table + column names) | Agent 2 (Database Architect) |
| SHAP value JSON structure in predictions table | Agent 3 (ML Architect) |
| Risk label taxonomy (low/medium/high/critical) | Agent 3 (ML Architect) |

---

## Implementation Order

**Step 6** — Final agent; runs after Agents 2 and 3 have delivered.  
Power BI development begins after the database is populated with real or synthetic data.
