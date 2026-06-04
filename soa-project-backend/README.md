# CodeLand.io Backend

This folder contains the Flask backend API for CodeLand.io. It provides authentication, user management, exercise management, code validation, score tracking, profile image upload support, database migrations, and tests.

## Table Of Contents

- [Overview](#overview)
- [Directory Structure](#directory-structure)
- [Technology Stack](#technology-stack)
- [Local Development](#local-development)
- [Environment Variables](#environment-variables)
- [Database](#database)
- [API Endpoints](#api-endpoints)
- [Authentication](#authentication)
- [Code Validation](#code-validation)
- [Profile Images And S3](#profile-images-and-s3)
- [Testing](#testing)
- [Useful Commands](#useful-commands)
- [Operational Notes](#operational-notes)

## Overview

The backend is a Flask application created through the app factory in `backend/project/__init__.py`. It registers four blueprint groups:

- `/api/auth`
- `/api/users`
- `/api/exercises`
- `/api/scores`

The API persists data in PostgreSQL through SQLAlchemy and Flask-SQLAlchemy. Passwords are hashed with Flask-Bcrypt. Authentication uses JWT tokens created with PyJWT. Profile image upload and retrieval use Amazon S3 through Boto3.

## Directory Structure

```text
soa-project-backend/
|-- README.md
|-- docker-compose-dev.yml
|-- scripts/
|-- backend/
    |-- Dockerfile-dev
    |-- entrypoint.sh
    |-- manage.py
    |-- requirements.txt
    |-- test_s3_config.py
    |-- taskdef_dev.json
    |-- LOGGING_README.md
    |-- migrations/
    |-- swagger/
    |-- project/
        |-- __init__.py
        |-- config.py
        |-- logger.py
        |-- middleware.py
        |-- api/
        |   |-- auth.py
        |   |-- users.py
        |   |-- exercises.py
        |   |-- scores.py
        |   |-- models.py
        |   |-- utils.py
        |   |-- image_utils.py
        |-- database/
        |-- tests/
```

## Technology Stack

- Python 3.12
- Flask 3.1.1
- Flask-SQLAlchemy and SQLAlchemy
- PostgreSQL and psycopg2
- Flask-Migrate / Alembic
- Flask-Bcrypt
- PyJWT
- Flask-CORS
- Gunicorn
- Boto3
- Pillow
- Pytest
- Docker Compose

## Local Development

Requirements:

- Docker
- Docker Compose

Start the backend and database:

```bash
cd soa-project-backend
docker-compose -f docker-compose-dev.yml up -d --build
```

Check container status:

```bash
docker-compose -f docker-compose-dev.yml ps
```

Follow backend logs:

```bash
docker-compose -f docker-compose-dev.yml logs -f backend
```

Local services:

- API: `http://localhost:5001/api`
- Health check: `http://localhost:5001/api/users/ping`
- PostgreSQL from host: `localhost:5435`
- PostgreSQL credentials: `postgres` / `postgres`

Important: `backend/entrypoint.sh` currently runs the following commands on container startup:

```bash
python manage.py recreate_db
python manage.py db stamp head
python manage.py seed_db
```

This resets the local database and seeds demo data every time the backend container starts.

## Environment Variables

The development compose file defines default values for the backend service:

```env
FLASK_APP=project/__init__.py
FLASK_DEBUG=1
APP_SETTINGS=project.config.DevelopmentConfig
DB_USER=postgres
DB_PASSWORD=postgres
DB_URL=db
DB_PORT=5432
DB_NAME=dev
SECRET_KEY=my_precious
PORT=80
STATIC_S3_BUCKET=soa-dev-profile-images
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=us-east-1
LOG_LEVEL=INFO
LOG_TO_STDOUT=false
```

Configuration classes live in `backend/project/config.py`:

- `DevelopmentConfig`
- `TestingConfig`
- `ProductionConfig`

## Database

The database image is built from `backend/project/database`. It creates:

```sql
CREATE DATABASE prod;
CREATE DATABASE dev;
CREATE DATABASE test;
```

Main SQLAlchemy models are in `backend/project/api/models.py`:

- `User`
- `Exercise`
- `Score`

Migration files live under `backend/migrations`.

Create a new migration after changing models:

```bash
docker-compose -f docker-compose-dev.yml exec backend python manage.py db migrate -m "describe change"
```

Apply migrations:

```bash
docker-compose -f docker-compose-dev.yml exec backend python manage.py db upgrade
```

Reset and seed the database manually:

```bash
docker-compose -f docker-compose-dev.yml exec backend python manage.py recreate_db
docker-compose -f docker-compose-dev.yml exec backend python manage.py seed_db
```

Seed data includes demo users, admin user, programming exercises, and placeholder score rows.

Sample user:

- Username: `longns`
- Email: `longmentor@cloudmentorpro.com`
- Password: `verysecure`

Sample admin:

- Username: `admnin1`
- Email: `admin1@a.c`
- Password: `123456`

## API Endpoints

All API paths are prefixed with `/api`.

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

## Authentication

Register or login returns an `auth_token`. Authenticated endpoints require:

```http
Authorization: Bearer <auth_token>
```

The auth decorator lives in `backend/project/api/utils.py`. Token encoding and decoding are implemented on the `User` model.

## Code Validation

The endpoint `POST /api/exercises/validate_code` receives:

- `exercise_id`
- `answer`

The backend loads the exercise test cases and solutions, executes the submitted Python answer in a namespace, evaluates each test case, compares the stringified result with the stored solution, and returns:

- `results`
- `user_results`
- `all_correct`

Security note: this currently uses Python `exec` and `eval`. This is acceptable for local demos or controlled environments only. Before public production use, run code in a real sandbox with timeouts, resource limits, and isolation.

## Profile Images And S3

Profile image helpers are in `backend/project/api/image_utils.py`.

Supported behavior:

- Validate image format and size.
- Upload profile images to S3.
- Store S3 URI on the `User` model.
- Generate presigned URLs for temporary image access.
- Retrieve the latest profile image under a user-specific S3 prefix.

Supported file extensions:

- `png`
- `jpg`
- `jpeg`
- `gif`

Maximum file size:

- 5 MB

S3 connectivity test:

```bash
cd soa-project-backend/backend
python test_s3_config.py
```

## Testing

Run the backend test suite through the Flask CLI command:

```bash
cd soa-project-backend
docker-compose -f docker-compose-dev.yml exec backend python manage.py run_tests
```

Or run pytest directly inside the container:

```bash
docker-compose -f docker-compose-dev.yml exec backend pytest project/tests -v
```

## Useful Commands

Start:

```bash
docker-compose -f docker-compose-dev.yml up -d --build
```

Stop:

```bash
docker-compose -f docker-compose-dev.yml down
```

Stop and remove volumes:

```bash
docker-compose -f docker-compose-dev.yml down -v
```

Stop and remove containers, volumes, and images:

```bash
docker-compose -f docker-compose-dev.yml down -v --rmi all
```

Open a shell in the backend container:

```bash
docker-compose -f docker-compose-dev.yml exec backend sh
```

## Operational Notes

- The development entrypoint resets and seeds the database on every backend container startup.
- The current health check endpoint is `/api/users/ping`.
- `LOGGING_README.md` contains additional logging notes.
- Swagger assets live in `backend/swagger`.
- Production should not use the development defaults for DB password, secret key, or debug mode.
- The code validation endpoint needs sandboxing before being exposed to untrusted public traffic.
