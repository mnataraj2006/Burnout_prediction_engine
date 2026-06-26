# Agent 5 — Frontend Architect
## Burnout Prediction Engine

> **Role**: Frontend Architect  
> **Priority**: 🟡 P2  
> **Depends On**: Agent 1 (Solution Architect), Agent 4 (Backend Architect)  
> **Blocks**: None (terminal agent)

---

## Responsibilities

The Frontend Architect owns the **complete React application design**. This agent answers:
- What pages exist and how do users navigate between them?
- What components are needed and how do they compose?
- How is global state (auth, user, theme) managed?
- How does the frontend communicate with the backend API?
- What do the dashboards and forms look like at a wireframe level?

---

## Expected Outputs

### 1. Application Page Map

| Route | Component | Auth | Role | Description |
|---|---|---|---|---|
| `/login` | `LoginPage` | ❌ | Public | Email/password login form |
| `/register` | `RegisterPage` | ❌ | Public | Self-registration form |
| `/dashboard` | `DashboardPage` | ✅ | hr_manager, admin | Main overview with KPI cards |
| `/employees` | `EmployeesPage` | ✅ | hr_manager, admin | Employee list with search/filter |
| `/employees/:id` | `EmployeeDetailPage` | ✅ | hr_manager, admin | Employee profile + risk history |
| `/predictions/new` | `NewPredictionPage` | ✅ | hr_manager, admin | Predict burnout risk form |
| `/predictions/:uuid` | `PredictionReportPage` | ✅ | hr_manager, admin | Full report with SHAP waterfall |
| `/interventions` | `InterventionsPage` | ✅ | hr_manager, admin | Active interventions list |
| `/profile` | `ProfilePage` | ✅ | Any | Own user profile settings |
| `/settings` | `SettingsPage` | ✅ | admin | Admin system settings |
| `*` | `NotFoundPage` | ❌ | Public | 404 page |

---

### 2. Component Hierarchy

```
App
├── Providers (AuthProvider, ThemeProvider, ToastProvider)
│
├── Router
│   ├── PublicRoute (wraps Login, Register)
│   │   └── AuthLayout
│   │       ├── LoginPage
│   │       └── RegisterPage
│   │
│   └── ProtectedRoute (checks JWT, redirects to /login if expired)
│       └── DashboardLayout
│           ├── Sidebar
│           │   ├── NavLogo
│           │   ├── NavItem (×6)
│           │   └── UserAvatarMenu
│           ├── TopBar
│           │   ├── PageTitle
│           │   ├── NotificationBell
│           │   └── ThemeToggle
│           │
│           └── [Page Content]
│               │
│               ├── DashboardPage
│               │   ├── KpiCardGrid
│               │   │   ├── KpiCard (Total Employees)
│               │   │   ├── KpiCard (High Risk Count)
│               │   │   ├── KpiCard (Avg Risk Score)
│               │   │   └── KpiCard (Interventions Active)
│               │   ├── RiskDistributionChart    ← Recharts PieChart
│               │   ├── DepartmentRiskBarChart   ← Recharts BarChart
│               │   └── RiskTrendLineChart       ← Recharts LineChart
│               │
│               ├── EmployeesPage
│               │   ├── EmployeeSearchBar
│               │   ├── DepartmentFilter
│               │   ├── RiskLabelFilter
│               │   ├── EmployeeTable
│               │   │   └── EmployeeRow (×N)
│               │   │       ├── RiskBadge
│               │   │       └── ActionMenu
│               │   └── Pagination
│               │
│               ├── EmployeeDetailPage
│               │   ├── EmployeeProfileCard
│               │   ├── RiskScoreTimeline       ← Recharts AreaChart
│               │   ├── LatestPredictionCard
│               │   └── InterventionHistoryList
│               │
│               ├── NewPredictionPage
│               │   ├── EmployeeSelector
│               │   └── PredictionForm
│               │       ├── WorkMetricsFieldset
│               │       ├── SurveyFieldset
│               │       └── SubmitButton
│               │
│               ├── PredictionReportPage
│               │   ├── RiskScoreHero           ← Large score + label
│               │   ├── ShapWaterfallChart      ← Custom Recharts bar
│               │   ├── FeatureContributionList
│               │   ├── RecommendationsCard
│               │   └── CreateInterventionModal
│               │
│               └── InterventionsPage
│                   ├── InterventionKanban
│                   │   ├── KanbanColumn (Planned)
│                   │   ├── KanbanColumn (In Progress)
│                   │   └── KanbanColumn (Completed)
│                   └── InterventionCard (×N)
```

---

### 3. Shared Component Library

#### Atoms (smallest, no dependencies)

| Component | Props | Description |
|---|---|---|
| `Button` | `variant`, `size`, `loading`, `disabled` | Primary/secondary/ghost/danger variants |
| `Input` | `label`, `error`, `type`, `icon` | Form input with validation state |
| `Badge` | `variant` (low/medium/high/critical) | Color-coded risk label badge |
| `Spinner` | `size` | Loading spinner |
| `Avatar` | `name`, `src`, `size` | User avatar with initials fallback |
| `Tooltip` | `content`, `placement` | Hover tooltip wrapper |
| `Divider` | — | Horizontal rule with optional label |

#### Molecules (compose atoms)

| Component | Description |
|---|---|
| `KpiCard` | Icon + metric value + trend arrow + label |
| `SearchInput` | Input + search icon + clear button |
| `SelectFilter` | Dropdown filter with label |
| `FormField` | Label + Input + error message block |
| `ConfirmDialog` | Modal with confirm/cancel action |
| `EmptyState` | Illustration + message for empty lists |
| `SkeletonLoader` | Shimmer placeholder during data fetch |

#### Organisms (full business components)

| Component | Description |
|---|---|
| `EmployeeTable` | Full data table with sort, filter, pagination |
| `PredictionForm` | Multi-section form for new prediction input |
| `ShapWaterfallChart` | Horizontal bar chart showing SHAP values |
| `RiskDistributionChart` | Donut chart of risk label distribution |
| `DepartmentRiskBarChart` | Grouped bar chart per department |
| `RiskTrendLineChart` | Time-series risk trend with tooltips |
| `InterventionKanban` | Drag-capable kanban board |

---

### 4. State Management Design

#### Global State (Zustand stores)

```
authStore
├── user: User | null
├── accessToken: string | null
├── isAuthenticated: boolean
├── login(credentials) → Promise<void>
├── logout() → void
└── refreshToken() → Promise<void>

uiStore
├── sidebarOpen: boolean
├── theme: 'light' | 'dark'
├── toggleSidebar() → void
└── toggleTheme() → void

notificationStore
├── toasts: Toast[]
├── addToast(toast) → void
└── removeToast(id) → void
```

#### Server State (React Query / TanStack Query)

| Query Key | Source | Description |
|---|---|---|
| `['employees', filters]` | `GET /employees/` | Paginated employee list |
| `['employee', id]` | `GET /employees/:id` | Single employee detail |
| `['predictions', filters]` | `GET /predictions/` | Prediction history |
| `['prediction', uuid]` | `GET /predictions/:uuid` | Single prediction + SHAP |
| `['dashboard-overview']` | `GET /dashboard/overview` | KPI cards data |
| `['risk-distribution']` | `GET /dashboard/risk-distribution` | Pie chart data |
| `['department-breakdown']` | `GET /dashboard/department-breakdown` | Bar chart data |
| `['risk-trend']` | `GET /dashboard/trend` | Line chart data |

---

### 5. API Service Layer

```
frontend/src/services/
├── api.ts             ← Axios instance, base URL, interceptors
│                        Interceptor: attach Bearer token
│                        Interceptor: 401 → call refreshToken → retry
│
├── authService.ts     ← login(), logout(), register(), refreshToken()
├── userService.ts     ← getMe(), updateMe(), getUsers()
├── employeeService.ts ← getEmployees(), getEmployee(), getRiskSummary()
├── predictionService.ts ← createPrediction(), getPredictions(), getPrediction()
├── dashboardService.ts  ← getOverview(), getRiskDistribution(), getTrend()
└── interventionService.ts ← getInterventions(), createIntervention(), updateIntervention()
```

---

### 6. Dashboard Wireframes (ASCII)

#### Dashboard Overview Page
```
┌──────────────────────────────────────────────────────────────────┐
│ 🔥 Burnout Prediction Engine          [🔔] [👤 Admin]  [🌙]     │
├──────────┬───────────────────────────────────────────────────────┤
│          │  Dashboard Overview                                    │
│ 🏠 Home  │                                                        │
│ 👥 Emp.  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐│
│ 🔮 Pred. │  │ 📊 Total │ │ 🔴 High  │ │ 📈 Avg   │ │ 🛠 Active││
│ 🛠 Interv│  │ 1,247    │ │ Risk: 89 │ │ Score    │ │ Interv.  ││
│ ⚙ Settings  │ Employees│ │ (+12%)   │ │ 0.62     │ │ 34       ││
│          │  └──────────┘ └──────────┘ └──────────┘ └──────────┘│
│          │                                                        │
│          │  ┌─────────────────────────┐  ┌─────────────────────┐│
│          │  │  Risk Distribution      │  │  Risk by Department ││
│          │  │    ●Low   32%           │  │  Engineering ████   ││
│          │  │    ●Med   41%    ◉      │  │  Marketing   ██     ││
│          │  │    ●High  19%           │  │  Sales       ███    ││
│          │  │    ●Crit   8%           │  │  HR          █      ││
│          │  └─────────────────────────┘  └─────────────────────┘│
│          │                                                        │
│          │  ┌──────────────────────────────────────────────────┐ │
│          │  │  Risk Score Trend — Last 12 Months               │ │
│          │  │  0.8 ┤                              ╭─╮          │ │
│          │  │  0.6 ┤         ╭──╮           ╭────╯  │         │ │
│          │  │  0.4 ┤ ╭───────╯  ╰───────────╯       ╰─        │ │
│          │  │      └──────────────────────────────────         │ │
│          │  └──────────────────────────────────────────────────┘ │
└──────────┴───────────────────────────────────────────────────────┘
```

#### Prediction Report Page
```
┌──────────────────────────────────────────────────────────────────┐
│ Prediction Report — John Doe (EMP-0042)                          │
├──────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  BURNOUT RISK SCORE                                         │  │
│  │                                                             │  │
│  │         ██████████████████████████████░░░░░              │  │
│  │                      0.78 / 1.00                           │  │
│  │                 🔴  HIGH RISK                              │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  SHAP Feature Contributions                                       │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │ avg_stress_level       ██████████████  +0.23              │  │
│  │ overtime_ratio         ████████████    +0.18              │  │
│  │ avg_mental_health      ████████        +0.14              │  │
│  │ avg_work_life_balance  █████           +0.09              │  │
│  │ leave_utilization_rate ░░░░░░░░       -0.12  (protective) │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  [ 🛠 Create Intervention ]  [ 📥 Download Report ]              │
└──────────────────────────────────────────────────────────────────┘
```

---

### 7. Navigation Flow

```
[Landing / Login]
        │ Success
        ▼
[Dashboard Overview]
        │
  ┌─────┴──────────────────────────┐
  │                                │
  ▼                                ▼
[Employees List]           [Interventions List]
  │                                │
  ▼                                ▼
[Employee Detail]          [Intervention Detail]
  │
  ├──► [New Prediction Form]
  │           │
  │           ▼
  └──► [Prediction Report]
              │
              └──► [Create Intervention Modal]
```

---

### 8. Design Tokens (Tailwind Config)

```
Colors:
  primary:    hsl(220, 90%, 56%)     ← Blue
  success:    hsl(142, 71%, 45%)     ← Green (low risk)
  warning:    hsl(38, 92%, 50%)      ← Amber (medium risk)
  danger:     hsl(0, 84%, 60%)       ← Red (high risk)
  critical:   hsl(280, 87%, 50%)     ← Purple (critical risk)
  surface:    hsl(222, 47%, 11%)     ← Dark background
  card:       hsl(222, 47%, 15%)     ← Card background

Typography:
  font-sans:  'Inter', sans-serif
  font-mono:  'JetBrains Mono', monospace

Spacing scale: 4px base unit
Border radius: 8px cards, 4px inputs, 20px badges
```

---

## Files Owned by This Agent

| File | Description |
|---|---|
| `docs/architecture/agent-05-frontend-architect.md` | This document |
| `docs/architecture/component-tree.md` | Full component hierarchy |
| `docs/architecture/wireframes.md` | All page wireframes |
| `docs/architecture/state-design.md` | Zustand + React Query design |
| `frontend/src/` | All source file scaffolds |

---

## Dependencies

| Input | From |
|---|---|
| System context and non-functional requirements | Agent 1 (Solution Architect) |
| API route spec (endpoints, request/response shapes) | Agent 4 (Backend Architect) |

---

## Implementation Order

**Step 5** — Runs after Agent 4 delivers the API route specification.  
No other agent depends on this agent's output.
