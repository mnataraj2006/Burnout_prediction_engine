# Frontend — Burnout Prediction Engine

## Overview

This directory contains the **React + TypeScript + Tailwind CSS** frontend for the Burnout Prediction Engine.

It provides:
- Employee burnout risk dashboard
- HR management interface
- Individual prediction reports with SHAP explanations
- Authentication flows (login, registration, role-based access)

---

## Directory Structure

```
frontend/
├── public/           # Static assets served directly (favicon, index.html)
├── src/
│   ├── assets/       # Images, fonts, and static media
│   ├── components/   # Reusable UI components (buttons, cards, charts)
│   ├── pages/        # Page-level components mapped to routes
│   ├── layouts/      # Layout wrappers (DashboardLayout, AuthLayout)
│   ├── services/     # Axios API client modules
│   ├── hooks/        # Custom React hooks
│   ├── contexts/     # React Context providers (Auth, Theme, etc.)
│   ├── types/        # TypeScript type/interface definitions
│   ├── utils/        # Pure helper functions
│   ├── styles/       # Global CSS and Tailwind config overrides
│   └── App.tsx       # Root component with router
└── package.json
```

---

## Setup (Local)

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

The dev server runs at `http://localhost:3000`.
