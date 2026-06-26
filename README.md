# 🔥 Burnout Prediction Engine

> A production-grade AI-powered system for predicting and preventing employee burnout using machine learning, explainable AI (SHAP), and real-time dashboards.

---

## 📌 Project Overview

The **Burnout Prediction Engine** leverages XGBoost classification models and SHAP-based explainability to identify at-risk employees early, enabling HR teams and management to take proactive wellness interventions.

---

## 🏗️ Technology Stack

| Layer | Technology |
|---|---|
| **Frontend** | React + TypeScript + Tailwind CSS |
| **Backend** | FastAPI (Python) |
| **Database** | MySQL + SQLAlchemy ORM |
| **Authentication** | JWT (JSON Web Tokens) |
| **Machine Learning** | XGBoost + SHAP |
| **Business Intelligence** | Power BI |
| **Containerization** | Docker + Docker Compose |
| **Deployment** | Render |
| **Version Control** | Git |

---

## 📁 Project Structure

```
Burnout_prediction_engine/
├── backend/          # FastAPI Python backend
├── frontend/         # React + TypeScript frontend
├── ml/               # ML training pipeline and models
├── dataset/          # Raw and processed datasets
├── powerbi/          # Power BI dashboards and exports
├── docs/             # Architecture, API, and proposal docs
├── deployment/       # Docker and Render deployment configs
└── tests/            # Unit and integration tests
```

---

## 🚀 Getting Started

> ⚠️ This scaffold is a placeholder. Application logic will be added incrementally.

### Prerequisites
- Python 3.11+
- Node.js 20+
- Docker & Docker Compose
- MySQL 8+

### Quick Start (Docker)

```bash
# Clone the repository
git clone <repo-url>
cd Burnout_prediction_engine

# Copy environment files
cp backend/.env.example backend/.env

# Launch all services
docker-compose up --build
```

---

## 👥 Team

| Role | Responsibility |
|---|---|
| ML Engineer | Model training, SHAP analysis |
| Backend Engineer | FastAPI, database, JWT auth |
| Frontend Engineer | React dashboard, UI components |
| Data Engineer | Dataset pipeline, preprocessing |
| DevOps | Docker, Render deployment |

---

## 📄 License

MIT License — see [LICENSE](./LICENSE) for details.
