# CodeLand.io Frontend

This folder contains the React frontend for CodeLand.io, an online programming exercise platform. The app provides authentication screens, dashboards, exercise solving pages, score history, profile management, public leaderboard views, and admin management screens for users and exercises.

![CodeLand.io banner](./docs/img/banner.png)

## Table Of Contents

- [Overview](#overview)
- [Directory Structure](#directory-structure)
- [Technology Stack](#technology-stack)
- [Local Development](#local-development)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [Routing](#routing)
- [API Integration](#api-integration)
- [Authentication](#authentication)
- [Docker](#docker)
- [Testing](#testing)
- [Operational Notes](#operational-notes)

## Overview

The frontend is a Vite-powered React single page application. It communicates with the Flask backend through the service layer in `src/services`. Server state is managed with TanStack Query, routing is handled by TanStack Router, and UI components are built with Chakra UI.

Main capabilities:

- Login, registration, logout, and persistent auth state.
- User dashboard and score progress summaries.
- Exercise list and exercise detail pages.
- Monaco Editor-powered coding UI.
- Code validation through the backend API.
- Score submission and score history.
- User profile and profile image upload.
- Admin user management.
- Admin exercise management.
- Public leaderboard.
- Light/dark theme support.

## Directory Structure

```text
soa-project-frontend/
|-- README.md
|-- package.json
|-- vite.config.ts
|-- vitest.config.ts
|-- tsconfig.json
|-- docker-compose.frontend.yml
|-- Dockerfile
|-- nginx.conf
|-- swagger.json
|-- docs/
|-- public/
|-- src/
    |-- App.tsx
    |-- main.tsx
    |-- components/
    |   |-- auth/
    |   |-- common/
    |   |-- dashboard/
    |   |-- exercises/
    |   |-- forms/
    |   |-- layout/
    |   |-- users/
    |-- contexts/
    |-- hooks/
    |   |-- queries/
    |-- lib/
    |-- pages/
    |   |-- auth/
    |   |-- dashboard/
    |   |-- exercises/
    |   |-- public/
    |   |-- users/
    |-- services/
    |-- test/
    |-- theme/
    |-- types/
    |-- utils/
```

## Technology Stack

- React 19
- TypeScript 5.8
- Vite 7
- Chakra UI
- TanStack Query
- TanStack Router
- Monaco Editor
- React Icons
- Framer Motion
- Vitest
- Testing Library
- ESLint

## Local Development

Requirements:

- Node.js 20 or newer
- npm
- A running backend API, usually `http://localhost:5001`

Install dependencies:

```bash
cd soa-project-frontend
npm install
```

Create the local environment file:

```bash
cp .env.example .env
```

Start Vite:

```bash
npm run dev
```

Open:

```text
http://localhost:5173
```

## Environment Variables

`.env.example`:

```env
VITE_API_URL=http://localhost:5001
VITE_APP_TITLE=CodeLand.io
VITE_APP_ENV=production
FRONTEND_PORT=3000
FRONTEND_DOMAIN=localhost
```

For local development, `VITE_API_URL=http://localhost:5001` is correct. The API client appends `/api`, so frontend requests are sent to:

```text
http://localhost:5001/api
```

## Available Scripts

```bash
npm run dev       # Start Vite development server
npm run build     # Type-check and build production assets
npm run preview   # Preview the production build locally
npm run lint      # Run ESLint
npm run test      # Run Vitest in interactive/watch mode
npm run test:run  # Run Vitest once
```

## Routing

Routes are defined in `src/lib/router.tsx`.

Main routes:

```text
/                         -> redirects to /dashboard
/auth/login
/auth/register
/auth/logout
/dashboard
/dashboard/profile
/dashboard/scores
/exercises
/exercises/$exerciseId
/exercises/management
/users
/users/management
/leaderboard
```

Layout components:

- `RootLayout`
- `AuthLayout`
- `DashboardLayout`
- `UserLayout`

Page components are lazy-loaded with `React.lazy` and wrapped in `Suspense`.

## API Integration

The service layer lives in `src/services`.

- `api.ts`: base API client, request helpers, JSON response handling, and `ApiError`.
- `auth.ts`: register, login, logout, current user status.
- `users.ts`: user list/detail/admin create, profile image upload/read/delete, validation helpers.
- `exercises.ts`: exercise list/detail/create/update, code validation, local search/filter helpers.
- `scores.ts`: score create/update/read and user progress calculations.

Query hooks live in `src/hooks/queries` and wrap TanStack Query calls for auth, users, exercises, and scores.

## Authentication

Authentication is managed by `src/contexts/AuthContext.tsx` and service helpers in `src/services/auth.ts`.

Behavior:

- Login/register responses store `auth_token` in `localStorage`.
- Authenticated requests send `Authorization: Bearer <token>`.
- Logout removes `auth_token` from `localStorage`.
- Current user status is loaded from `/api/auth/status`.

## Docker

The frontend has a Docker setup in `docker-compose.frontend.yml`.

Start frontend-only Docker service:

```bash
cd soa-project-frontend
docker-compose -f docker-compose.frontend.yml up -d --build
```

Default Docker URL:

```text
http://localhost:3000
```

The Dockerfile currently runs Vite in host mode inside the container.

## Testing

Run Vitest in watch mode:

```bash
npm run test
```

Run the test suite once:

```bash
npm run test:run
```

Test files are located under `src/test`.

## Operational Notes

- Keep `VITE_API_URL` pointed at the backend host without the `/api` suffix. The API client appends `/api` automatically.
- The backend health check should be available at `http://localhost:5001/api/users/ping`.
- Do not commit `node_modules`, `.env`, `dist`, or cache folders.
- `swagger.json` is included for API reference, but the frontend services are the source of truth for how the UI currently calls the backend.
- The frontend expects JWT auth tokens from the backend and stores them in `localStorage` under `auth_token`.
