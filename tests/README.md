# Tests — Burnout Prediction Engine

## Overview

This directory contains all automated tests for the project.

| Sub-directory | Purpose |
|---|---|
| `backend/` | pytest unit and integration tests for FastAPI |
| `frontend/` | Vitest / React Testing Library component and page tests |
| `ml/` | Tests for data preprocessing, model training, and SHAP outputs |

---

## Running Tests

### Backend (pytest)
```bash
cd backend
pytest tests/ -v --cov=app --cov-report=html
```

### Frontend (Vitest)
```bash
cd frontend
npm run test
```

### ML Tests
```bash
cd ml
pytest ../tests/ml/ -v
```

---

## Testing Standards

- **Coverage target**: ≥ 80% for backend services
- **Test naming**: `test_<feature>_<scenario>.py`
- **Fixtures**: Defined in `conftest.py` at each test level
- **CI**: Tests run automatically on every pull request
