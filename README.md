# Team Management Platform

An enterprise HR and project management web application built with **Spring Boot 3.5** and **React 19**, featuring organization-scoped data isolation, role-based access control, attendance & payroll workflows, and sprint/issue tracking.

## Key Features

### Human Resource Management (HRM)
- **Employee & Org Management:** Employee profiles, contracts, departments, positions, and organization chart.
- **Leave & Attendance:** Multi-step leave approval workflow (`PM → Accounting`) and GPS-validated attendance tracking.
- **Payroll & Reporting:** Attendance-based salary calculation with PDF/Excel export (`iText7`, `Apache POI`).

### Project & Time Tracking
- **Agile Project Management:** Kanban boards, sprint planning, issue tracking, dependencies, and custom fields.
- **Time & Resource Tracking:** Task-level time logging, resource allocation, calendar events, and basic Gantt/analytics views.

### Platform & Security
- **Authentication & RBAC:** JWT access/refresh tokens, Google OAuth, rate limiting (`Bucket4j`), and company/project-level role permissions (`Owner`, `Admin`, `HR Manager`, `Project Manager`, `Member`).
- **Organization Isolation & Plan Gating:** Request-scoped company context with UI, route-guard, and backend enforcement across subscription tiers.
- **Storage & Notifications:** File management with Google Drive integration, email alerts (`JavaMailSender`), and in-app notifications.

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Java 21, Spring Boot 3.5, Spring Data JPA / Hibernate, Spring Security, SpringDoc OpenAPI |
| **Database** | PostgreSQL (production/dev), H2 (testing) |
| **Frontend** | React 19, Vite, TailwindCSS 4, Zustand, TanStack Query & Table, Recharts |
| **Auth & Security** | JWT (`jjwt`), Google OAuth, Bucket4j Rate Limiting |
| **DevOps & Tools** | Docker & Docker Compose, GitHub Actions CI/CD, Render, Vercel, Playwright |

## Project Structure

```text
Company-project/
├── BE/
│   ├── src/main/java/DoAn/BE/
│   │   ├── auth/           # JWT authentication, refresh tokens, Google OAuth
│   │   ├── company/        # Organization management, roles, subscription plans
│   │   ├── hrm/            # Employees, contracts, leave requests, attendance, payroll
│   │   ├── project/        # Projects, sprints, issues, Kanban boards
│   │   ├── timetracking/   # Work logs and time reports
│   │   ├── calendar/       # Calendar events and attendees
│   │   ├── storage/        # File uploads and Google Drive integration
│   │   ├── notification/   # In-app notifications and email triggers
│   │   ├── analytics/      # HR and project metrics
│   │   ├── audit/          # Activity and audit logging
│   │   └── common/         # Shared configs, security, filters, exceptions
│   ├── docs/               # PostgreSQL schema DDL, indexes, and seed scripts
│   ├── Dockerfile
│   └── pom.xml
├── frontend-web-v2/
│   ├── src/
│   │   ├── app/            # App entry and providers
│   │   ├── features/       # Domain feature modules
│   │   ├── pages/          # Route-level views
│   │   ├── layouts/        # Auth and dashboard layouts
│   │   └── shared/         # Reusable UI components, hooks, stores
│   ├── Dockerfile
│   └── package.json
├── .github/workflows/      # CI/CD build & deploy pipeline
├── docker-compose.yml      # Full-stack PostgreSQL + Backend + Frontend setup
└── render.yaml             # Render deployment configuration
```

## Getting Started

### Option 1: Docker Compose

```bash
docker compose up --build
```

- Frontend: `http://localhost`
- Backend API: `http://localhost:8080`
- Swagger UI: `http://localhost:8080/swagger-ui.html`

### Option 2: Local Development

**1. Backend (Spring Boot)**

Create `BE/.env` with your PostgreSQL and JWT settings (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `JWT_SECRET`, `ENCRYPTION_KEY`), initialize the schema using `BE/docs/01_setup.sql`, then run:

```bash
cd BE
./mvnw spring-boot:run
```

**2. Frontend (React + Vite)**

```bash
cd frontend-web-v2
npm install
npm run dev
```

Frontend runs at `http://localhost:5173`.
