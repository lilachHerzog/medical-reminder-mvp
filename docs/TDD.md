# Medical Reminder App - Technical Design Document

**Version:** 1.0  
**Date:** 2026-02-08  
**Status:** Draft

---

## 1. Overview

This document describes the technical architecture for the Medical Reminder MVP - a mobile application that helps users track and remember to schedule medical appointments.

### Tech Stack Summary

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Backend** | Python 3.11 + Flask | Developer familiarity, rapid development |
| **API** | Flask-RESTful + Flask-RESTX | RESTful design with auto-generated Swagger docs |
| **Database** | PostgreSQL 15 | Robust, industry standard, great for portfolio |
| **ORM** | SQLAlchemy 2.0 | Pythonic, powerful, migration support |
| **Migrations** | Alembic | Database versioning |
| **Authentication** | JWT (PyJWT + Flask-JWT-Extended) | Stateless, scalable |
| **Background Jobs** | Celery + Redis | Scheduled notifications |
| **Push Notifications** | Firebase Cloud Messaging (FCM) | Cross-platform support |
| **Containerization** | Docker + docker-compose | Consistent environments, deployment-ready |
| **Testing** | pytest + pytest-cov | Comprehensive testing |
| **CI/CD** | GitHub Actions | Automated testing and deployment |
| **Cloud** | Railway / Render / AWS | Easy deployment with free tiers |

---

## 2. Architecture

### 2.1 High-Level Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Mobile App    │────▶│   Flask API     │────▶│   PostgreSQL    │
│  (React Native) │     │   (Backend)     │     │   (Database)    │
└─────────────────┘     └────────┬────────┘     └─────────────────┘
                                 │
                    ┌────────────┼────────────┐
                    ▼            ▼            ▼
            ┌───────────┐ ┌───────────┐ ┌───────────┐
            │   Redis   │ │  Celery   │ │    FCM    │
            │  (Broker) │ │ (Worker)  │ │  (Push)   │
            └───────────┘ └───────────┘ └───────────┘
                                 │
                                 ▼
                        ┌───────────────┐
                        │ Google Calendar│
                        │     API       │
                        └───────────────┘
```

### 2.2 Project Structure

```
medical-reminder-mvp/
├── docs/
│   ├── PRD.md
│   └── TDD.md
├── backend/
│   ├── app/
│   │   ├── __init__.py          # Flask app factory
│   │   ├── config.py            # Configuration
│   │   ├── extensions.py        # Flask extensions
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   ├── user.py
│   │   │   ├── specialty.py
│   │   │   ├── medical_reminder.py
│   │   │   ├── prerequisite.py
│   │   │   └── notification.py
│   │   ├── api/
│   │   │   ├── __init__.py
│   │   │   ├── auth.py
│   │   │   ├── users.py
│   │   │   ├── reminders.py
│   │   │   ├── specialties.py
│   │   │   └── notifications.py
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── auth_service.py
│   │   │   ├── reminder_service.py
│   │   │   ├── notification_service.py
│   │   │   └── google_calendar_service.py
│   │   ├── tasks/
│   │   │   ├── __init__.py
│   │   │   └── notification_tasks.py
│   │   └── utils/
│   │       ├── __init__.py
│   │       ├── decorators.py
│   │       └── validators.py
│   ├── migrations/               # Alembic migrations
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── test_auth.py
│   │   ├── test_reminders.py
│   │   └── test_notifications.py
│   ├── Dockerfile
│   ├── requirements.txt
│   └── run.py
├── docker-compose.yml
├── .github/
│   └── workflows/
│       └── ci.yml
├── .env.example
└── README.md
```

---

## 3. Database Schema

### 3.1 ER Diagram

```mermaid
erDiagram
    User ||--o{ MedicalReminder : has
    User ||--o{ Specialty : creates_custom
    Specialty ||--o{ MedicalReminder : categorizes
    MedicalReminder ||--o{ PreRequisite : contains
    MedicalReminder ||--o{ Notification : triggers

    User {
        uuid id PK
        string email UK
        string password_hash
        string name
        date birth_date
        enum gender
        enum hmo
        time preferred_reminder_time
        enum reminder_frequency
        boolean post_appointment_reminder
        timestamp created_at
        timestamp updated_at
    }

    Specialty {
        uuid id PK
        string name
        string name_he
        int default_interval_months
        enum gender_specific
        int min_age
        boolean is_system
        uuid user_id FK
    }

    MedicalReminder {
        uuid id PK
        uuid user_id FK
        uuid specialty_id FK
        string doctor_name
        enum status
        date target_date
        int reminder_lead_days
        datetime scheduled_date
        date completed_date
        date snooze_until
        text notes
        string google_calendar_event_id
        timestamp created_at
        timestamp updated_at
    }

    PreRequisite {
        uuid id PK
        uuid medical_reminder_id FK
        string description
        boolean is_completed
        timestamp completed_at
    }

    Notification {
        uuid id PK
        uuid medical_reminder_id FK
        enum type
        timestamp scheduled_for
        timestamp sent_at
        enum status
    }
```

### 3.2 Enums

```python
class Gender(enum.Enum):
    MALE = "male"
    FEMALE = "female"
    OTHER = "other"

class HMO(enum.Enum):
    CLALIT = "clalit"
    MACCABI = "maccabi"
    MEUHEDET = "meuhedet"
    LEUMIT = "leumit"
    OTHER = "other"

class ReminderFrequency(enum.Enum):
    DAILY = "daily"
    EVERY_2_DAYS = "every_2_days"
    WEEKLY = "weekly"

class ReminderStatus(enum.Enum):
    WAITING = "waiting"
    REMINDER_SENT = "reminder_sent"
    SNOOZED = "snoozed"
    SCHEDULED = "scheduled"
    COMPLETED = "completed"
    CANCELLED = "cancelled"

class NotificationType(enum.Enum):
    SCHEDULE_REMINDER = "schedule_reminder"
    RECURRING = "recurring"
    POST_APPOINTMENT = "post_appointment"

class NotificationStatus(enum.Enum):
    PENDING = "pending"
    SENT = "sent"
    FAILED = "failed"
    SNOOZED = "snoozed"
```

---

## 4. API Design

### 4.1 Authentication Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/auth/register` | Register new user |
| POST | `/api/v1/auth/login` | Login, returns JWT |
| POST | `/api/v1/auth/refresh` | Refresh JWT token |
| POST | `/api/v1/auth/forgot-password` | Send password reset email |
| POST | `/api/v1/auth/reset-password` | Reset password with token |

### 4.2 User Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/users/me` | Get current user profile |
| PUT | `/api/v1/users/me` | Update user profile |
| PUT | `/api/v1/users/me/preferences` | Update notification preferences |
| DELETE | `/api/v1/users/me` | Delete account |

### 4.3 Medical Reminder Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/reminders` | List all reminders (with filters) |
| POST | `/api/v1/reminders` | Create new reminder |
| GET | `/api/v1/reminders/:id` | Get reminder details |
| PUT | `/api/v1/reminders/:id` | Update reminder |
| DELETE | `/api/v1/reminders/:id` | Delete reminder |
| POST | `/api/v1/reminders/:id/schedule` | Mark as scheduled |
| POST | `/api/v1/reminders/:id/complete` | Mark as completed |
| POST | `/api/v1/reminders/:id/snooze` | Snooze reminder |
| POST | `/api/v1/reminders/:id/cancel` | Cancel reminder |

### 4.4 Pre-requisite Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/reminders/:id/prerequisites` | List prerequisites |
| POST | `/api/v1/reminders/:id/prerequisites` | Add prerequisite |
| PUT | `/api/v1/prerequisites/:id` | Update prerequisite |
| DELETE | `/api/v1/prerequisites/:id` | Delete prerequisite |
| POST | `/api/v1/prerequisites/:id/complete` | Mark as completed |

### 4.5 Specialty Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/specialties` | List all specialties |
| POST | `/api/v1/specialties` | Create custom specialty |
| DELETE | `/api/v1/specialties/:id` | Delete custom specialty |

### 4.6 Query Parameters for Filtering

`GET /api/v1/reminders` supports:
- `status` - Filter by status
- `specialty_id` - Filter by specialty
- `doctor_name` - Search by doctor name
- `from_date`, `to_date` - Date range
- `sort_by` - Sort field (target_date, created_at)
- `order` - asc/desc
- `page`, `per_page` - Pagination

---

## 5. API Request/Response Examples

### 5.1 Register User

```http
POST /api/v1/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "name": "John Doe",
  "birth_date": "1985-03-15",
  "gender": "male",
  "hmo": "clalit"
}
```

**Response (201):**
```json
{
  "message": "Registration successful",
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "name": "John Doe"
  },
  "access_token": "eyJ...",
  "refresh_token": "eyJ..."
}
```

### 5.2 Create Medical Reminder

```http
POST /api/v1/reminders
Authorization: Bearer <token>

{
  "specialty_id": "uuid-of-dentist",
  "doctor_name": "Dr. Smith",
  "target_date": "2027-01-15",
  "reminder_lead_days": 90,
  "prerequisites": [
    {"description": "No eating 2 hours before"}
  ]
}
```

### 5.3 Schedule Appointment

```http
POST /api/v1/reminders/:id/schedule
Authorization: Bearer <token>

{
  "scheduled_date": "2027-01-20T10:00:00",
  "add_to_google_calendar": true
}
```

---

## 6. Authentication

### 6.1 JWT Structure

```python
# Access Token (15 min expiry)
{"sub": "user-uuid", "exp": 123, "type": "access"}

# Refresh Token (30 days expiry)
{"sub": "user-uuid", "exp": 123, "type": "refresh"}
```

### 6.2 Password Security
- Hashing: bcrypt (salt rounds = 12)
- Requirements: 8+ chars, 1 uppercase, 1 lowercase, 1 number

---

## 7. Background Jobs (Celery)

| Task | Schedule | Description |
|------|----------|-------------|
| `check_reminders` | Hourly | Find reminders due for notification |
| `send_notifications` | Every 5 min | Send pending push notifications |
| `cleanup_old_notifications` | Daily | Archive old notifications |

---

## 8. Docker Configuration

### docker-compose.yml

```yaml
version: '3.8'

services:
  api:
    build: ./backend
    ports:
      - "5000:5000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/medreminder
      - REDIS_URL=redis://redis:6379/0
    depends_on:
      - db
      - redis

  db:
    image: postgres:15
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=medreminder
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine

  celery_worker:
    build: ./backend
    command: celery -A app.tasks worker --loglevel=info
    depends_on:
      - db
      - redis

  celery_beat:
    build: ./backend
    command: celery -A app.tasks beat --loglevel=info
    depends_on:
      - db
      - redis

volumes:
  postgres_data:
```

---

## 9. Testing Strategy

| Type | Tool | Coverage |
|------|------|----------|
| Unit Tests | pytest | 80%+ |
| Integration | pytest + testcontainers | Key flows |
| API Tests | pytest + requests | All endpoints |

---

## 10. CI/CD (GitHub Actions)

```yaml
name: CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
      - run: pip install -r backend/requirements.txt
      - run: pytest --cov=app
```

---

## 11. Implementation Phases

### Phase 1: Foundation (Week 1-2)
- [ ] Project setup (Flask, Docker, PostgreSQL)
- [ ] Database models and migrations
- [ ] User authentication
- [ ] Basic tests

### Phase 2: Core Features (Week 3-4)
- [ ] Medical reminder CRUD
- [ ] Prerequisite management
- [ ] Specialty management
- [ ] Filtering and search

### Phase 3: Notifications (Week 5-6)
- [ ] Celery + Redis setup
- [ ] Notification scheduling
- [ ] FCM integration
- [ ] Snooze functionality

### Phase 4: Integrations (Week 7)
- [ ] Google Calendar OAuth
- [ ] Calendar event creation
- [ ] Post-appointment flow

### Phase 5: Polish (Week 8)
- [ ] Comprehensive testing
- [ ] API docs (Swagger)
- [ ] Deployment
- [ ] README

---

## 12. Security Checklist

- [ ] HTTPS only
- [ ] Password hashing (bcrypt)
- [ ] JWT with short expiration
- [ ] Rate limiting on auth
- [ ] Input validation
- [ ] SQL injection prevention
- [ ] CORS configuration
- [ ] Environment variables for secrets
