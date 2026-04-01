# Notification Service

## Overview

This project is a centralized notification service designed to send
messages across multiple channels such as Email, SMS, and Push
notifications.

The system supports: 
- Multi-channel delivery 
- User preferences (opt-in
/ opt-out channel) 
- Retry mechanism with exponential
backoff 
- Rate limiting 

------------------------------------------------------------------------

## Tech Stack

  - FastAPI

  - PostgreSQL

  - Redis                                     
  | Used for queueing and rate limiting

  - RQ (Redis Queue)
  | Simple background job processing

  - SQLAlchemy
  | ORM

  - Alembic                                   
  | Database migrations

  - Pytest

------------------------------------------------------------------------

## Setup Instructions (Local Development)

### 1. Clone the repository
```
git clone https://github.com/vshal-ch/klarixai-assignment-notification-service.git 
```
```
cd notification-service
```
------------------------------------------------------------------------

### 2. Create virtual environment
```
python -m venv .venv 
```
```
source .venv/bin/activate 
```
------------------------------------------------------------------------

### 3. Install dependencies
```
pip install -r requirements.txt
```
------------------------------------------------------------------------

### 4. Setup environment variables

Create a `.env` file:

DATABASE_URL=postgresql://user:password@localhost:5432/notifications
REDIS_HOST=localhost 
REDIS_PORT=6379

| Ensure postgres and redis processes are running on the given ports.

------------------------------------------------------------------------

### 5. Run database migrations

alembic upgrade head

------------------------------------------------------------------------

### 6. Start services

#### Start FastAPI server

uvicorn src.main:app --reload --port 8000

| Ensure log folder is created

------------------------------------------------------------------------


#### Start worker (with scheduler for retries)

rq worker --with-scheduler critical high normal low

------------------------------------------------------------------------

#### Start mock receiver

uvicorn receiver:app --port 9000

------------------------------------------------------------------------

## 🧪 Running Tests

### Run all tests

pytest

------------------------------------------------------------------------

### Run specific test

pytest tests/services/test_notification_service.py

------------------------------------------------------------------------

### Test Coverage

-   Unit tests (service logic with mocks)
-   Integration tests (API)
-   Worker tests (processing + retry logic)

------------------------------------------------------------------------

## API Documentation

Available automatically via FastAPI:

-   Swagger UI:\
    http://localhost:8000/docs

-   ReDoc:\
    http://localhost:8000/redoc

------------------------------------------------------------------------

## Key Endpoints

### Create Notification

POST /notifications

------------------------------------------------------------------------

### Get Notification Status

GET /notifications/{id}

------------------------------------------------------------------------

### Get User Notifications

GET /users/{userId}/notifications

------------------------------------------------------------------------

### Manage User Preferences

POST /users/{userId}/preferences\
GET /users/{userId}/preferences

------------------------------------------------------------------------

## Assumptions Made

-   Channels are pre-seeded in the database (no API for managing them)
-   Notifications can be either template-based or plain messages
-   Template rendering is strict (fails if required variables are
    missing)
-   Retry mechanism uses exponential backoff (max 3 retries)
-   Rate limiting is enforced using Redis (100 notifications per user
    per hour)
-   External providers (Email/SMS/Push) are mocked via a separate
    service
-   Logging is structured (JSON format) and written to files
-   Priority is handled using multiple queues (critical → high → normal
    → low)

