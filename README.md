# CodeLand.io

CodeLand.io is an online programming practice platform built as a small SOA-style workspace. It includes a React frontend, a Flask backend, PostgreSQL storage, and AWS CloudFormation infrastructure templates.

The platform lets users register, sign in, solve Python coding exercises, validate submissions against test cases, save score history, and track learning progress. Admin users can manage users and exercises.

## Workspace Layout

```text
D:\project1
|-- soa-project-frontend/   # React + TypeScript single page app
|-- soa-project-backend/    # Flask API, PostgreSQL models, tests, Docker dev setup
|-- soa-project-infra/      # AWS CloudFormation infrastructure templates
|-- venv/                   # Local virtual environment artifact, not part of the app
```

## System Architecture

Local development:

```mermaid
flowchart LR
    Browser["Browser :5173"] --> Frontend["React / Vite"]
    Frontend --> API["Flask API :5001"]
    API --> DB["PostgreSQL :5435"]
```

Production-oriented AWS design:

```mermaid
flowchart LR
    User["User"] --> Frontend["Frontend hosting"]
    Frontend --> ALB["Application Load Balancer"]
    ALB --> App["Backend compute: EC2 Auto Scaling Group"]
    App --> DB["PostgreSQL / RDS"]
    App --> S3["S3 profile images"]
    App --> SSM["SSM Parameter Store"]
    App --> Secrets["Secrets Manager"]
    Admin["Admin"] --> Bastion["Bastion via SSM Session Manager"]
    Bastion --> DB
```

## Main Technologies

Frontend:

- React 19
- TypeScript 5.8
- Vite 7
- Chakra UI
- TanStack Router
- TanStack Query
- Monaco Editor
- Vitest and Testing Library

Backend:

- Python 3.12
- Flask 3.1
- Flask-SQLAlchemy and SQLAlchemy
- PostgreSQL
- Flask-Migrate / Alembic
- PyJWT and Flask-Bcrypt
- Boto3 and Pillow for profile image upload support
- Pytest
- Docker Compose for local development

Infrastructure:

- AWS CloudFormation
- VPC, public/private subnets, NAT Gateway, S3 Gateway Endpoint
- ALB, EC2 Launch Template, Auto Scaling Group, AMI Builder
- S3, CloudFront, SSM Parameter Store, Secrets Manager
- Bastion host via AWS Systems Manager Session Manager

## Subprojects

### Frontend

Path: `soa-project-frontend`

The frontend is a React single page application. It defines routes in `src/lib/router.tsx`, API clients in `src/services`, server-state hooks in `src/hooks/queries`, and reusable UI components in `src/components`.

Common routes:

- `/auth/login`
- `/auth/register`
- `/dashboard`
- `/dashboard/profile`
- `/dashboard/scores`
- `/exercises`
- `/exercises/$exerciseId`
- `/exercises/management`
- `/users`
- `/users/management`
- `/leaderboard`

See [soa-project-frontend/README.md](soa-project-frontend/README.md) for details.

### Backend

Path: `soa-project-backend`

The backend is a Flask API. The app factory in `backend/project/__init__.py` registers these API groups:

- `/api/auth`
- `/api/users`
- `/api/exercises`
- `/api/scores`

Main models live in `backend/project/api/models.py`:

- `User`
- `Exercise`
- `Score`

See [soa-project-backend/README.md](soa-project-backend/README.md) for details.

### Infrastructure

Path: `soa-project-infra`

The infrastructure folder contains a unified CloudFormation template set under `cfn-template`. It covers VPC networking, security groups, SSM parameters, CloudFront/S3 assets, AMI Builder, bastion, and EC2/ASG compute.

See [soa-project-infra/README.md](soa-project-infra/README.md) for details.

## Quick Start

### 1. Start Backend And Database

Requirements:

- Docker
- Docker Compose

```bash
cd soa-project-backend
docker-compose -f docker-compose-dev.yml up -d --build
```

Local backend URLs:

- API base URL: `http://localhost:5001/api`
- Health check: `http://localhost:5001/api/users/ping`
- PostgreSQL host port: `localhost:5435`
- PostgreSQL local credentials: `postgres` / `postgres`

Important local behavior: `backend/entrypoint.sh` currently runs `recreate_db`, `db stamp head`, and `seed_db` every time the backend container starts. This is useful for demos, but it resets local database data.

### 2. Start Frontend

Requirements:

- Node.js 20 or newer
- npm

```bash
cd soa-project-frontend
npm install
cp .env.example .env
npm run dev
```

The frontend runs at:

```text
http://localhost:5173
```

The default `.env.example` points `VITE_API_URL` to `http://localhost:5001`.

## Common Commands

Backend:

```bash
cd soa-project-backend

docker-compose -f docker-compose-dev.yml up -d --build
docker-compose -f docker-compose-dev.yml ps
docker-compose -f docker-compose-dev.yml logs -f backend
docker-compose -f docker-compose-dev.yml down
docker-compose -f docker-compose-dev.yml down -v
```

Frontend:

```bash
cd soa-project-frontend

npm run dev
npm run build
npm run preview
npm run lint
npm run test
npm run test:run
```

## Tests

Backend tests:

```bash
cd soa-project-backend
docker-compose -f docker-compose-dev.yml exec backend python manage.py run_tests
```

Frontend tests:

```bash
cd soa-project-frontend
npm run test:run
```

## Seed Accounts

`python manage.py seed_db` creates sample users and exercises.

Sample user:

- Username: `longns`
- Email: `longmentor@cloudmentorpro.com`
- Password: `verysecure`

Sample admin:

- Username: `admnin1`
- Email: `admin1@a.c`
- Password: `123456`

## API Summary

All backend endpoints are prefixed with `/api`.

Auth:

```text
POST /api/auth/register
POST /api/auth/login
GET  /api/auth/logout
GET  /api/auth/status
```

Users:

```text
GET    /api/users/ping
GET    /api/users/
GET    /api/users/<user_id>
POST   /api/users/
POST   /api/users/admin_create
POST   /api/users/<user_id>/profile-image
GET    /api/users/<user_id>/profile-image
DELETE /api/users/<user_id>/profile-image
```

Exercises:

```text
GET  /api/exercises/ping
GET  /api/exercises/
GET  /api/exercises/<exercise_id>
POST /api/exercises/validate_code
POST /api/exercises/
PUT  /api/exercises/<exercise_id>
```

Scores:

```text
GET  /api/scores/ping
GET  /api/scores/
GET  /api/scores/user
GET  /api/scores/user/<score_id>
POST /api/scores/
PUT  /api/scores/<exercise_id>
```

Authenticated endpoints expect:

```http
Authorization: Bearer <auth_token>
```

## Current Implementation Notes

- The backend code validation endpoint uses Python `exec` and `eval` against user-submitted code. Do not expose this to untrusted public traffic without a real sandbox, time limits, resource limits, and process isolation.
- The backend dev entrypoint resets the local database on container startup.
- Root-level `venv/`, frontend `node_modules/`, `.env` files, build output, and cache folders should not be committed.
- Some older README files previously had encoding issues; this workspace now uses English ASCII-safe README content.
