# Backend — Burnout Prediction Engine

## Overview

This directory contains the **FastAPI** Python backend for the Burnout Prediction Engine.

It handles:
- RESTful API endpoints
- JWT-based authentication and authorization
- MySQL database access via SQLAlchemy ORM
- ML model inference (XGBoost + SHAP)
- Business logic and data validation

---

## Directory Structure

```
backend/
├── app/
│   ├── api/         # Route definitions and HTTP handlers
│   ├── auth/        # JWT token creation, verification, dependencies
│   ├── models/      # SQLAlchemy ORM table models
│   ├── schemas/     # Pydantic request/response schemas
│   ├── services/    # Business logic layer (service classes)
│   ├── database/    # DB engine, session factory, base class
│   ├── ml/          # ML model loader and inference utilities
│   ├── utils/       # Shared helpers (logging, exceptions, etc.)
│   └── main.py      # FastAPI app entry point
├── alembic/         # Database migration scripts
├── requirements.txt # Python dependencies
├── .env.example     # Environment variable template
└── .gitignore
```

---

## Setup (Local)

```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate     # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Copy and configure environment
cp .env.example .env

# Run database migrations
alembic upgrade head

# Start development server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

## API Documentation

Once running, interactive docs are available at:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`
