# Agent 4 — Backend Architect
## Burnout Prediction Engine

> **Role**: Backend Architect  
> **Priority**: 🟠 P1 — Parallel with Agent 3  
> **Depends On**: Agent 1 (Solution Architect), Agent 2 (Database Architect)  
> **Blocks**: Agent 5 (Frontend Architect)

---

## Responsibilities

The Backend Architect owns the **complete FastAPI application design**. This agent answers:
- What API routes exist, what do they accept, and what do they return?
- How is JWT authentication and role-based authorization implemented?
- How are services, schemas, and routers organized?
- How does the backend call the ML inference module?
- What middleware, error handling, and logging patterns apply?

---

## Expected Outputs

### 1. FastAPI Application Structure

```
backend/app/
├── main.py                  ← App factory: creates FastAPI(), registers routers, CORS
│
├── api/
│   ├── __init__.py
│   ├── deps.py              ← Shared FastAPI dependencies (get_db, get_current_user)
│   ├── v1/
│   │   ├── __init__.py
│   │   ├── router.py        ← Aggregates all v1 sub-routers
│   │   ├── auth.py          ← /auth endpoints
│   │   ├── users.py         ← /users endpoints
│   │   ├── employees.py     ← /employees endpoints
│   │   ├── predictions.py   ← /predictions endpoints
│   │   ├── interventions.py ← /interventions endpoints
│   │   └── departments.py   ← /departments endpoints
│
├── auth/
│   ├── __init__.py
│   ├── jwt.py               ← Token create/decode/verify
│   ├── password.py          ← bcrypt hashing utilities
│   └── dependencies.py      ← get_current_user, require_role()
│
├── models/
│   ├── __init__.py          ← Import all models here for Alembic discovery
│   ├── user.py
│   ├── employee.py
│   ├── department.py
│   ├── work_metrics.py
│   ├── survey_response.py
│   ├── prediction.py
│   ├── intervention.py
│   ├── refresh_token.py
│   └── audit_log.py
│
├── schemas/
│   ├── __init__.py
│   ├── auth.py              ← LoginRequest, TokenResponse, RefreshRequest
│   ├── user.py              ← UserCreate, UserRead, UserUpdate
│   ├── employee.py          ← EmployeeCreate, EmployeeRead, EmployeeList
│   ├── department.py        ← DepartmentCreate, DepartmentRead
│   ├── work_metrics.py      ← WorkMetricsCreate, WorkMetricsRead
│   ├── survey_response.py   ← SurveyCreate, SurveyRead
│   ├── prediction.py        ← PredictionRequest, PredictionResponse
│   ├── intervention.py      ← InterventionCreate, InterventionRead
│   └── common.py            ← PaginatedResponse[T], ApiResponse[T]
│
├── services/
│   ├── __init__.py
│   ├── auth_service.py      ← login(), refresh_token(), revoke_token()
│   ├── user_service.py      ← CRUD for users
│   ├── employee_service.py  ← CRUD for employees, risk summary
│   ├── prediction_service.py← orchestrate ML call, store result
│   ├── intervention_service.py
│   ├── audit_service.py     ← log_event() helper
│   └── dashboard_service.py ← aggregate metrics for dashboard
│
├── database/
│   ├── __init__.py
│   ├── engine.py            ← create_engine(), SessionLocal
│   ├── base.py              ← declarative_base()
│   └── session.py           ← get_db() async generator
│
├── ml/
│   ├── __init__.py
│   ├── predictor.py         ← BurnoutPredictor class (load, predict, explain)
│   └── schemas.py           ← PredictionResult dataclass
│
├── utils/
│   ├── __init__.py
│   ├── logger.py            ← Structured JSON logging
│   ├── exceptions.py        ← Custom HTTP exceptions
│   ├── response.py          ← Standardized response builder
│   └── pagination.py        ← Pagination helper utilities
│
└── core/
    ├── __init__.py
    └── config.py            ← Settings class (pydantic-settings, reads .env)
```

---

### 2. Complete API Route Specification

#### Auth Routes — `/api/v1/auth`

| Method | Path | Auth Required | Role | Description |
|---|---|---|---|---|
| `POST` | `/auth/login` | ❌ | Public | Email/password login → JWT tokens |
| `POST` | `/auth/refresh` | ❌ | Public | Exchange refresh token → new access token |
| `POST` | `/auth/logout` | ✅ | Any | Revoke refresh token |
| `POST` | `/auth/register` | ❌ | Public | Create employee account (email verification pending) |

**POST /auth/login — Request/Response:**
```
Request:  { "email": str, "password": str }
Response: {
  "access_token":  str,
  "refresh_token": str,
  "token_type":    "bearer",
  "expires_in":    1800
}
```

---

#### User Routes — `/api/v1/users`

| Method | Path | Auth | Role | Description |
|---|---|---|---|---|
| `GET` | `/users/me` | ✅ | Any | Get own profile |
| `PUT` | `/users/me` | ✅ | Any | Update own profile |
| `GET` | `/users/` | ✅ | admin | List all users (paginated) |
| `GET` | `/users/{uuid}` | ✅ | admin, hr_manager | Get user by UUID |
| `PUT` | `/users/{uuid}` | ✅ | admin | Update any user |
| `DELETE` | `/users/{uuid}` | ✅ | admin | Deactivate user |

---

#### Employee Routes — `/api/v1/employees`

| Method | Path | Auth | Role | Description |
|---|---|---|---|---|
| `GET` | `/employees/` | ✅ | hr_manager, admin | List employees (paginated, filtered) |
| `GET` | `/employees/{id}` | ✅ | hr_manager, admin, self | Get employee detail |
| `POST` | `/employees/` | ✅ | admin | Create employee record |
| `PUT` | `/employees/{id}` | ✅ | admin, hr_manager | Update employee |
| `GET` | `/employees/{id}/risk-summary` | ✅ | hr_manager, admin | Risk score history |
| `GET` | `/employees/{id}/predictions` | ✅ | hr_manager, admin | All predictions for employee |

---

#### Prediction Routes — `/api/v1/predictions`

| Method | Path | Auth | Role | Description |
|---|---|---|---|---|
| `POST` | `/predictions/` | ✅ | hr_manager, admin | Trigger new prediction |
| `GET` | `/predictions/` | ✅ | hr_manager, admin | List all predictions (paginated) |
| `GET` | `/predictions/{uuid}` | ✅ | hr_manager, admin | Get single prediction with SHAP |
| `GET` | `/predictions/summary` | ✅ | hr_manager, admin | Org-wide risk statistics |

**POST /predictions/ — Request/Response:**
```
Request: {
  "employee_id": int,
  "work_metrics": { ...18 feature fields... }
}
Response: {
  "uuid": str,
  "risk_score": float,
  "risk_label": "low" | "medium" | "high" | "critical",
  "shap_values": { feature_name: float, ... },
  "top_risk_factors": [{ "feature": str, "impact": float, "direction": str }],
  "base_value": float,
  "created_at": datetime
}
```

---

#### Dashboard Routes — `/api/v1/dashboard`

| Method | Path | Auth | Role | Description |
|---|---|---|---|---|
| `GET` | `/dashboard/overview` | ✅ | hr_manager, admin | Org-level KPI cards |
| `GET` | `/dashboard/risk-distribution` | ✅ | hr_manager, admin | Risk breakdown by label |
| `GET` | `/dashboard/department-breakdown` | ✅ | hr_manager, admin | Risk by department |
| `GET` | `/dashboard/trend` | ✅ | hr_manager, admin | Risk score trend over time |

---

#### Intervention Routes — `/api/v1/interventions`

| Method | Path | Auth | Role | Description |
|---|---|---|---|---|
| `POST` | `/interventions/` | ✅ | hr_manager, admin | Create intervention |
| `GET` | `/interventions/` | ✅ | hr_manager, admin | List all interventions |
| `GET` | `/interventions/{id}` | ✅ | hr_manager, admin | Get intervention detail |
| `PUT` | `/interventions/{id}` | ✅ | hr_manager, admin | Update status / outcome |

---

### 3. JWT Authentication Design

```
Token Strategy: Two-token pattern

┌─────────────────────────────────────────────────────────────┐
│  ACCESS TOKEN (short-lived)                                 │
│  - Expiry:    30 minutes                                    │
│  - Algorithm: HS256                                         │
│  - Payload:   { sub: user_uuid, role, iat, exp }            │
│  - Storage:   Memory (JS variable, NOT localStorage)        │
│  - Used on:   Every API request in Authorization header     │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  REFRESH TOKEN (long-lived)                                 │
│  - Expiry:    7 days                                        │
│  - Storage:   httpOnly cookie (NOT accessible to JS)        │
│  - DB Record: SHA-256 hash stored in refresh_tokens table   │
│  - Rotation:  New refresh token issued on every refresh     │
│  - Revocation: Token hash deleted on logout                 │
└─────────────────────────────────────────────────────────────┘

Authentication Flow:
  1. POST /auth/login
     ← Set-Cookie: refresh_token=<token>; HttpOnly; Secure; SameSite=Strict
     ← { access_token, expires_in }

  2. Client stores access_token in memory

  3. API calls: Authorization: Bearer <access_token>

  4. On 401: POST /auth/refresh (cookie sent automatically)
     ← New access_token + rotated refresh cookie

  5. POST /auth/logout → revokes refresh_token in DB
```

---

### 4. Role-Based Authorization

| Role | Can Access |
|---|---|
| `admin` | All endpoints, user management, system config |
| `hr_manager` | All employee and prediction endpoints (own org) |
| `employee` | Own profile, own prediction reports only |

```python
# Dependency pattern (pseudocode — not implementation):
# require_roles("admin", "hr_manager") decorates route handlers
# get_current_user() extracts user from JWT and fetches from DB
```

---

### 5. Standardized Response Format

All API responses follow this envelope:

```json
{
  "success": true,
  "data": { ... },
  "message": "Prediction created successfully",
  "meta": {
    "page": 1,
    "total": 150,
    "per_page": 20
  }
}
```

Error responses:
```json
{
  "success": false,
  "error": {
    "code": "PREDICTION_FAILED",
    "message": "Feature vector validation failed: avg_stress_level out of range",
    "details": { ... }
  }
}
```

---

### 6. Middleware Stack

| Middleware | Purpose |
|---|---|
| `CORSMiddleware` | Allow frontend origin, block others |
| `TrustedHostMiddleware` | Whitelist allowed hostnames |
| Request ID Middleware | Attach `X-Request-ID` to every request |
| Logging Middleware | Log method, path, status, latency |
| Error Handler | Catch unhandled exceptions → 500 response |

---

### 7. Health Check Endpoint

```
GET /health
Response: {
  "status": "healthy",
  "version": "0.1.0",
  "db": "connected",
  "ml_model": "loaded",
  "timestamp": "2026-06-26T12:00:00Z"
}
```

---

## Files Owned by This Agent

| File | Description |
|---|---|
| `docs/architecture/agent-04-backend-architect.md` | This document |
| `docs/architecture/api-routes.md` | Full route table |
| `docs/architecture/auth-design.md` | JWT auth flow detail |
| `docs/architecture/service-map.md` | Service → repository dependency map |
| `backend/app/` | All Python module scaffolds |

---

## Dependencies

| Input | From |
|---|---|
| Module boundaries and system flow | Agent 1 (Solution Architect) |
| Table schema and relationships | Agent 2 (Database Architect) |
| ML inference interface contract | Agent 3 (ML Architect) |

---

## Implementation Order

**Step 4** — Runs in parallel with Agent 3 (ML Architect).  
Frontend Architect (Agent 5) waits for the API route specification before designing service calls.
