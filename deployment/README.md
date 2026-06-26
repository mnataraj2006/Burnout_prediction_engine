# Deployment — Burnout Prediction Engine

## Overview

This directory contains deployment configurations for Docker and Render.

| Sub-directory | Purpose |
|---|---|
| `docker/` | Dockerfiles for backend and frontend services |
| `render/` | Render.com service configuration files (`render.yaml`) |

---

## Docker

Three containers are orchestrated via `docker-compose.yml` in the project root:

| Container | Image | Port |
|---|---|---|
| `burnout_db` | mysql:8.0 | 3306 |
| `burnout_backend` | Python 3.11 + FastAPI | 8000 |
| `burnout_frontend` | Node 20 + Vite | 3000 |

### Build & Run

```bash
# From project root
docker-compose up --build

# Rebuild a single service
docker-compose up --build backend
```

---

## Render Deployment

Render services are configured in `render/render.yaml`.  
Connect the GitHub repository to Render and it will auto-deploy on push to `main`.

### Services on Render
- **Web Service**: FastAPI backend
- **Static Site**: React frontend build
- **Database**: Managed MySQL (or connect to PlanetScale)
