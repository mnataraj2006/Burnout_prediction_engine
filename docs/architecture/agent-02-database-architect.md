# Agent 2 — Database Architect
## Burnout Prediction Engine

> **Role**: Database Architect  
> **Priority**: 🔴 P0 — Parallel with Agent 1  
> **Depends On**: Agent 1 (Solution Architect)  
> **Blocks**: Agent 3 (ML Architect), Agent 4 (Backend Architect), Agent 6 (BI Architect)

---

## Responsibilities

The Database Architect owns the **complete MySQL data model** for the system. This agent answers:
- What tables exist and what columns do they contain?
- How are tables related (foreign keys, cardinality)?
- How is the schema normalized (3NF target)?
- What indexes are needed for query performance?
- How are migrations managed with Alembic?

---

## Expected Outputs

### 1. Complete MySQL Schema

#### Table: `users`
Stores all system users (HR managers, admins, employees with portal access).

```sql
CREATE TABLE users (
    id              INT UNSIGNED    AUTO_INCREMENT PRIMARY KEY,
    uuid            CHAR(36)        NOT NULL UNIQUE,          -- Public-facing ID
    email           VARCHAR(255)    NOT NULL UNIQUE,
    hashed_password VARCHAR(255)    NOT NULL,
    full_name       VARCHAR(150)    NOT NULL,
    role            ENUM('admin', 'hr_manager', 'employee') NOT NULL DEFAULT 'employee',
    is_active       BOOLEAN         NOT NULL DEFAULT TRUE,
    is_verified     BOOLEAN         NOT NULL DEFAULT FALSE,
    created_at      DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    last_login_at   DATETIME        NULL,
    INDEX idx_users_email (email),
    INDEX idx_users_role (role),
    INDEX idx_users_uuid (uuid)
);
```

#### Table: `departments`
Lookup table for organizational departments.

```sql
CREATE TABLE departments (
    id          INT UNSIGNED    AUTO_INCREMENT PRIMARY KEY,
    name        VARCHAR(100)    NOT NULL UNIQUE,
    description TEXT            NULL,
    created_at  DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

#### Table: `employees`
Core employee records linked to users.

```sql
CREATE TABLE employees (
    id              INT UNSIGNED    AUTO_INCREMENT PRIMARY KEY,
    user_id         INT UNSIGNED    NOT NULL UNIQUE,
    department_id   INT UNSIGNED    NOT NULL,
    employee_code   VARCHAR(50)     NOT NULL UNIQUE,           -- HR system code
    designation     VARCHAR(150)    NOT NULL,
    date_of_joining DATE            NOT NULL,
    date_of_birth   DATE            NULL,
    gender          ENUM('male', 'female', 'other', 'prefer_not_to_say') NULL,
    employment_type ENUM('full_time', 'part_time', 'contract') NOT NULL DEFAULT 'full_time',
    manager_id      INT UNSIGNED    NULL,                       -- Self-referencing FK
    is_active       BOOLEAN         NOT NULL DEFAULT TRUE,
    created_at      DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    FOREIGN KEY (user_id)       REFERENCES users(id)       ON DELETE CASCADE,
    FOREIGN KEY (department_id) REFERENCES departments(id) ON DELETE RESTRICT,
    FOREIGN KEY (manager_id)    REFERENCES employees(id)   ON DELETE SET NULL,

    INDEX idx_employees_department (department_id),
    INDEX idx_employees_manager (manager_id),
    INDEX idx_employees_code (employee_code)
);
```

#### Table: `work_metrics`
Quantitative work-related measurements per employee per period.

```sql
CREATE TABLE work_metrics (
    id                      INT UNSIGNED    AUTO_INCREMENT PRIMARY KEY,
    employee_id             INT UNSIGNED    NOT NULL,
    period_start            DATE            NOT NULL,           -- Start of measurement period
    period_end              DATE            NOT NULL,
    hours_worked_weekly     DECIMAL(5,2)    NOT NULL,           -- Average weekly hours
    overtime_hours_weekly   DECIMAL(5,2)    NOT NULL DEFAULT 0,
    leave_days_taken        INT UNSIGNED    NOT NULL DEFAULT 0,
    leave_days_entitled     INT UNSIGNED    NOT NULL DEFAULT 20,
    remote_work_days        INT UNSIGNED    NOT NULL DEFAULT 0,
    meetings_per_week       INT UNSIGNED    NOT NULL DEFAULT 0,
    deadlines_missed        INT UNSIGNED    NOT NULL DEFAULT 0,
    tasks_completed         INT UNSIGNED    NOT NULL DEFAULT 0,
    productivity_score      DECIMAL(4,2)    NULL,               -- 0.00 to 10.00
    created_at              DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (employee_id) REFERENCES employees(id) ON DELETE CASCADE,
    INDEX idx_work_metrics_employee (employee_id),
    INDEX idx_work_metrics_period (period_start, period_end),
    UNIQUE KEY uq_employee_period (employee_id, period_start, period_end)
);
```

#### Table: `survey_responses`
Psychometric survey data capturing subjective wellbeing.

```sql
CREATE TABLE survey_responses (
    id                      INT UNSIGNED    AUTO_INCREMENT PRIMARY KEY,
    employee_id             INT UNSIGNED    NOT NULL,
    survey_date             DATE            NOT NULL,
    stress_level            TINYINT UNSIGNED NOT NULL,          -- 1-10 Likert scale
    job_satisfaction        TINYINT UNSIGNED NOT NULL,          -- 1-10
    work_life_balance       TINYINT UNSIGNED NOT NULL,          -- 1-10
    manager_support         TINYINT UNSIGNED NOT NULL,          -- 1-10
    team_collaboration      TINYINT UNSIGNED NOT NULL,          -- 1-10
    career_growth_outlook   TINYINT UNSIGNED NOT NULL,          -- 1-10
    workload_manageability  TINYINT UNSIGNED NOT NULL,          -- 1-10
    recognition_frequency   TINYINT UNSIGNED NOT NULL,          -- 1-10
    physical_health_rating  TINYINT UNSIGNED NOT NULL,          -- 1-10
    mental_health_rating    TINYINT UNSIGNED NOT NULL,          -- 1-10
    comments                TEXT            NULL,               -- Optional free text
    created_at              DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (employee_id) REFERENCES employees(id) ON DELETE CASCADE,
    INDEX idx_survey_employee (employee_id),
    INDEX idx_survey_date (survey_date)
);
```

#### Table: `predictions`
ML model output records — one row per inference call.

```sql
CREATE TABLE predictions (
    id              INT UNSIGNED        AUTO_INCREMENT PRIMARY KEY,
    uuid            CHAR(36)            NOT NULL UNIQUE,
    employee_id     INT UNSIGNED        NOT NULL,
    requested_by    INT UNSIGNED        NOT NULL,               -- FK to users.id
    model_version   VARCHAR(50)         NOT NULL,               -- e.g. "xgb_v1.2"
    risk_score      DECIMAL(5,4)        NOT NULL,               -- 0.0000 to 1.0000
    risk_label      ENUM('low', 'medium', 'high', 'critical') NOT NULL,
    risk_threshold  DECIMAL(5,4)        NOT NULL DEFAULT 0.5000,
    feature_vector  JSON                NOT NULL,               -- Input features snapshot
    shap_values     JSON                NULL,                   -- Per-feature SHAP values
    top_risk_factors JSON               NULL,                   -- Top 5 driving features
    notes           TEXT                NULL,
    created_at      DATETIME            NOT NULL DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (employee_id)  REFERENCES employees(id) ON DELETE CASCADE,
    FOREIGN KEY (requested_by) REFERENCES users(id)     ON DELETE RESTRICT,
    INDEX idx_predictions_employee (employee_id),
    INDEX idx_predictions_risk_label (risk_label),
    INDEX idx_predictions_created (created_at),
    INDEX idx_predictions_uuid (uuid)
);
```

#### Table: `interventions`
HR actions taken after a high-risk prediction.

```sql
CREATE TABLE interventions (
    id              INT UNSIGNED    AUTO_INCREMENT PRIMARY KEY,
    prediction_id   INT UNSIGNED    NOT NULL,
    employee_id     INT UNSIGNED    NOT NULL,
    assigned_to     INT UNSIGNED    NOT NULL,                   -- HR manager user_id
    type            ENUM('counseling', 'leave', 'workload_reduction',
                         'mentoring', 'recognition', 'other') NOT NULL,
    description     TEXT            NULL,
    status          ENUM('planned', 'in_progress', 'completed', 'cancelled') NOT NULL DEFAULT 'planned',
    planned_date    DATE            NULL,
    completed_date  DATE            NULL,
    outcome_rating  TINYINT UNSIGNED NULL,                      -- 1-5, filled post-completion
    created_at      DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    FOREIGN KEY (prediction_id) REFERENCES predictions(id) ON DELETE CASCADE,
    FOREIGN KEY (employee_id)   REFERENCES employees(id)   ON DELETE CASCADE,
    FOREIGN KEY (assigned_to)   REFERENCES users(id)       ON DELETE RESTRICT,
    INDEX idx_interventions_employee (employee_id),
    INDEX idx_interventions_status (status)
);
```

#### Table: `refresh_tokens`
Tracks issued JWT refresh tokens for rotation and revocation.

```sql
CREATE TABLE refresh_tokens (
    id          INT UNSIGNED    AUTO_INCREMENT PRIMARY KEY,
    user_id     INT UNSIGNED    NOT NULL,
    token_hash  VARCHAR(255)    NOT NULL UNIQUE,                -- SHA-256 of the token
    expires_at  DATETIME        NOT NULL,
    revoked     BOOLEAN         NOT NULL DEFAULT FALSE,
    created_at  DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_refresh_user (user_id),
    INDEX idx_refresh_token (token_hash),
    INDEX idx_refresh_expires (expires_at)
);
```

#### Table: `audit_logs`
Immutable audit trail of all significant system events.

```sql
CREATE TABLE audit_logs (
    id          INT UNSIGNED    AUTO_INCREMENT PRIMARY KEY,
    user_id     INT UNSIGNED    NULL,                           -- NULL if system action
    action      VARCHAR(100)    NOT NULL,                       -- e.g. "prediction.create"
    entity_type VARCHAR(100)    NOT NULL,                       -- e.g. "prediction"
    entity_id   INT UNSIGNED    NULL,
    ip_address  VARCHAR(45)     NULL,                           -- IPv4 or IPv6
    user_agent  VARCHAR(500)    NULL,
    payload     JSON            NULL,                           -- Before/after snapshot
    created_at  DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_audit_user (user_id),
    INDEX idx_audit_action (action),
    INDEX idx_audit_entity (entity_type, entity_id),
    INDEX idx_audit_created (created_at)
);
```

---

### 2. Entity-Relationship Diagram

```
┌──────────┐          ┌──────────────┐
│  users   │ 1──────< │  employees   │
│──────────│          │──────────────│
│ id (PK)  │          │ id (PK)      │
│ uuid     │          │ user_id (FK) │──────── users
│ email    │          │ dept_id (FK) │──────── departments
│ password │          │ manager_id   │──┐
│ role     │          │ emp_code     │  │ self-ref
│ is_active│          └──────┬───────┘  │
└──────────┘                 │          └─────► employees
                             │ 1
                    ─────────┴──────────────────────────
                    │                  │                 │
                    ▼ M                ▼ M               ▼ M
           ┌────────────────┐  ┌──────────────┐  ┌────────────┐
           │  work_metrics  │  │survey_response│  │ predictions│
           │────────────────│  │──────────────│  │────────────│
           │ id (PK)        │  │ id (PK)      │  │ id (PK)    │
           │ employee_id(FK)│  │ employee_id  │  │ employee_id│
           │ period_start   │  │ survey_date  │  │ risk_score │
           │ hours_worked   │  │ stress_level │  │ risk_label │
           │ overtime_hours │  │ satisfaction │  │ shap_values│
           └────────────────┘  └──────────────┘  └─────┬──────┘
                                                        │ 1
                                                        ▼ M
                                                 ┌──────────────┐
                                                 │ interventions│
                                                 │──────────────│
                                                 │ id (PK)      │
                                                 │ prediction_id│
                                                 │ assigned_to  │
                                                 │ type         │
                                                 │ status       │
                                                 └──────────────┘

┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│departments   │     │refresh_tokens│     │ audit_logs   │
│──────────────│     │──────────────│     │──────────────│
│ id (PK)      │     │ user_id (FK) │     │ user_id      │
│ name         │     │ token_hash   │     │ action       │
│ description  │     │ expires_at   │     │ entity_type  │
└──────────────┘     └──────────────┘     └──────────────┘
```

---

### 3. Normalization Analysis

| Table | Normal Form | Notes |
|---|---|---|
| `users` | 3NF | No transitive dependencies |
| `departments` | 3NF | Pure lookup table |
| `employees` | 3NF | Dept extracted to `departments` table |
| `work_metrics` | 3NF | Period-scoped, no derived columns stored |
| `survey_responses` | 3NF | Composite scores computed at query time |
| `predictions` | 3NF | JSON columns for variable-length ML data |
| `interventions` | 3NF | References prediction, not duplicating it |
| `refresh_tokens` | 3NF | Token hash only, not raw token |
| `audit_logs` | 3NF | Append-only, no updates |

---

### 4. Index Strategy

| Table | Index | Rationale |
|---|---|---|
| `users` | `email`, `role`, `uuid` | Login lookup, role filter, API ID |
| `employees` | `department_id`, `manager_id`, `employee_code` | Hierarchy queries |
| `work_metrics` | `employee_id`, `(period_start, period_end)` | Timeline queries |
| `survey_responses` | `employee_id`, `survey_date` | Employee history |
| `predictions` | `employee_id`, `risk_label`, `created_at`, `uuid` | Dashboard queries |
| `interventions` | `employee_id`, `status` | Active intervention queries |
| `audit_logs` | `user_id`, `action`, `created_at` | Audit trail queries |

---

### 5. Migration Plan (Alembic)

| Migration | Version | Description |
|---|---|---|
| `001_initial_schema` | v001 | Create all 8 tables |
| `002_seed_departments` | v002 | Insert default departments |
| `003_seed_admin_user` | v003 | Insert default admin account |
| `004_add_prediction_indexes` | v004 | Add composite indexes for BI queries |

---

## Files Owned by This Agent

| File | Description |
|---|---|
| `docs/architecture/agent-02-database-architect.md` | This document |
| `docs/architecture/db-schema.md` | Full DDL with all CREATE TABLE statements |
| `docs/architecture/er-diagram.md` | Detailed ER diagram (ASCII + Mermaid) |
| `backend/app/models/__init__.py` | ORM model imports (scaffold only) |
| `backend/alembic/versions/` | Migration scripts (to be implemented) |

---

## Dependencies

| Input | From |
|---|---|
| Module responsibility map | Agent 1 (Solution Architect) |
| Entity types needed by the API | Agent 4 (Backend Architect — collaborative) |

---

## Implementation Order

**Step 2** — Deliver after Agent 1.  
Backend Architect (Agent 4) and ML Architect (Agent 3) both wait for this schema before designing their layers.
