# Agent 1 — Solution Architect
## Burnout Prediction Engine

> **Role**: Solution Architect  
> **Priority**: 🔴 P0 — Must complete first  
> **Depends On**: None  
> **Blocks**: All other agents

---

## Responsibilities

The Solution Architect owns the **entire system design** from 30,000 feet. This agent answers:
- What components exist and how do they communicate?
- What are the boundaries between frontend, backend, ML, and BI?
- How does data flow from ingestion to prediction to visualization?
- What are the non-functional requirements (security, scalability, availability)?

---

## Expected Outputs

### 1. System Architecture Overview
A narrative + diagram describing all system components and their relationships:

| Component | Technology | Role |
|---|---|---|
| Frontend | React + JavaScript + Tailwind | User-facing dashboard and forms |
| Backend API | FastAPI (Python 3.11) | Business logic, auth, ML orchestration |
| Database | MySQL 8.0 + SQLAlchemy | Persistent data store |
| ML Engine | XGBoost + SHAP + scikit-learn | Burnout risk prediction |
| BI Layer | Power BI | Executive dashboards and reporting |
| Auth | JWT (HS256) | Stateless token-based authentication |
| Container | Docker + Docker Compose | Local dev and staging |
| Deployment | Render.com | Cloud hosting |

### 2. System Architecture Diagram (ASCII)

```
┌─────────────────────────────────────────────────────────┐
│                        CLIENTS                          │
│  ┌──────────────────┐          ┌──────────────────┐    │
│  │  React Frontend  │          │  Power BI Desktop │    │
│  │  (Port 3000)     │          │  (Direct MySQL)   │    │
│  └────────┬─────────┘          └────────┬──────────┘    │
│           │ HTTPS/REST                  │ MySQL Protocol │
└───────────┼─────────────────────────────┼───────────────┘
            │                             │
┌───────────▼─────────────────────────────┼───────────────┐
│                     BACKEND LAYER                        │
│  ┌─────────────────────────────────┐    │               │
│  │       FastAPI Application       │    │               │
│  │  ┌──────────┐  ┌─────────────┐  │    │               │
│  │  │ Auth/JWT │  │ API Routers │  │    │               │
│  │  └──────────┘  └─────────────┘  │    │               │
│  │  ┌──────────┐  ┌─────────────┐  │    │               │
│  │  │ Services │  │  ML Engine  │  │    │               │
│  │  └──────────┘  └──────┬──────┘  │    │               │
│  └─────────────────────  │  ───────┘    │               │
│                           │              │               │
│  ┌────────────────────────▼─────────────▼──────────┐   │
│  │               MySQL Database                     │   │
│  │  users | employees | predictions | audit_logs   │   │
│  └──────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────┘
            │
┌───────────▼──────────────┐
│       ML PIPELINE         │
│  XGBoost Model + SHAP    │
│  (Offline Training)      │
│  Output: .pkl artifact   │
└──────────────────────────┘
```

### 3. Module Responsibility Map

| Module | Owner | Responsibility |
|---|---|---|
| `backend/app/api/` | Backend Architect | HTTP route handlers |
| `backend/app/auth/` | Backend Architect | JWT token logic |
| `backend/app/models/` | Database Architect | ORM table definitions |
| `backend/app/schemas/` | Backend Architect | Pydantic I/O contracts |
| `backend/app/services/` | Backend Architect | Business logic layer |
| `backend/app/database/` | Database Architect | DB session management |
| `backend/app/ml/` | ML Architect | Model loader & inference |
| `ml/scripts/` | ML Architect | Training pipeline |
| `frontend/src/components/` | Frontend Architect | UI component library |
| `frontend/src/pages/` | Frontend Architect | Route-level pages |
| `frontend/src/services/` | Frontend Architect | Axios API clients |
| `powerbi/dashboards/` | BI Architect | .pbix dashboard files |

### 4. Data Flow Specification

#### Flow A — User Authentication
```
[Browser] → POST /api/auth/login
         ← {access_token, refresh_token}
         → Set in memory / httpOnly cookie
         → Attach Bearer token to all subsequent requests
```

#### Flow B — Burnout Prediction Request
```
[HR User fills form] → POST /api/predictions/
                     → Backend validates schema (Pydantic)
                     → Backend calls ml.predict(features)
                     → XGBoost model runs inference
                     → SHAP generates explanation values
                     ← {risk_score, risk_label, shap_values}
                     → Stored in DB (predictions table)
                     ← Dashboard updates with new result
```

#### Flow C — Dashboard Data Load
```
[Dashboard page loads] → GET /api/employees/?page=1
                       → GET /api/predictions/summary
                       ← Paginated employee list + risk metrics
                       → Recharts renders risk charts
```

#### Flow D — Power BI Refresh
```
[Power BI Scheduled Refresh] → Direct MySQL connection
                             → Executes predefined queries
                             → Refreshes dataset
                             → Updates published reports
```

### 5. Non-Functional Requirements

| Requirement | Target | Approach |
|---|---|---|
| **API Response Time** | < 500ms (p95) | FastAPI async, DB indexing |
| **ML Inference Time** | < 200ms | Pre-loaded model in memory |
| **Authentication** | Stateless JWT | HS256, 30min access token |
| **Authorization** | Role-based (RBAC) | Roles: admin, hr_manager, employee |
| **Data Privacy** | PII anonymization | Employee IDs, no raw names in ML |
| **Availability** | 99% uptime | Render auto-restart, health checks |
| **Scalability** | Horizontal | Stateless API, DB connection pool |

### 6. Security Design

| Concern | Mitigation |
|---|---|
| SQL Injection | SQLAlchemy ORM (parameterized queries) |
| XSS | React default escaping, CSP headers |
| CSRF | SameSite cookies, CORS whitelist |
| Secrets Exposure | `.env` excluded from Git, Render env vars |
| Token Theft | Short-lived access tokens (30 min), refresh rotation |
| API Abuse | Rate limiting middleware (planned) |

### 7. Environment Strategy

| Environment | Frontend | Backend | Database |
|---|---|---|---|
| **Development** | `localhost:3000` (Vite) | `localhost:8000` (uvicorn --reload) | Docker MySQL |
| **Staging** | Render Static Site | Render Web Service | Render MySQL |
| **Production** | Render Static Site | Render Web Service | Render MySQL |

---

## Files Owned by This Agent

| File | Type | Description |
|---|---|---|
| `docs/architecture/agent-01-solution-architect.md` | Planning | This document |
| `docs/architecture/system-overview.md` | Architecture | Component diagram |
| `docs/architecture/data-flow.md` | Architecture | All data flow sequences |
| `docs/architecture/module-map.md` | Architecture | Module ownership grid |
| `docs/architecture/nfr.md` | Architecture | Non-functional requirements |

---

## Dependencies

- **Inputs**: None (foundation agent)
- **Outputs consumed by**: All 5 remaining agents

---

## Implementation Order

**Step 1** — This agent delivers first.  
All other agents read this document before starting their own design.
