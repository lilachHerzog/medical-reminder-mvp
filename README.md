# 🏥 Medical Reminder

> Never miss a medical appointment again. A smart reminder system that helps you track and schedule your healthcare visits.

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-3.0-green.svg)](https://flask.palletsprojects.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-blue.svg)](https://postgresql.org)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://docker.com)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 📋 Problem

In most healthcare systems, appointments can only be booked 3 months in advance. But doctors recommend follow-ups in 6 months, a year, or longer. **Result**: People forget to schedule and miss important check-ups.

## 💡 Solution

Medical Reminder tracks your upcoming medical visits and sends persistent reminders until you schedule. Features include:

- ⏰ **Smart Reminders** - Configurable lead time and frequency
- 🔄 **Recurring Notifications** - Keep reminding until you take action
- 📅 **Google Calendar Sync** - Scheduled appointments sync automatically
- ✅ **Pre-requisite Checklists** - Track what needs to be done before each visit
- 📊 **Visit History** - See your complete medical timeline by specialty

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Backend** | Python 3.11, Flask, Flask-RESTX |
| **Database** | PostgreSQL 15, SQLAlchemy, Alembic |
| **Auth** | JWT (Flask-JWT-Extended) |
| **Background Jobs** | Celery, Redis |
| **Push Notifications** | Firebase Cloud Messaging |
| **Containerization** | Docker, docker-compose |
| **Testing** | pytest, pytest-cov |
| **CI/CD** | GitHub Actions |
| **API Docs** | OpenAPI/Swagger (auto-generated) |

## 🏗️ Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Mobile App    │────▶│   Flask API     │────▶│   PostgreSQL    │
└─────────────────┘     └────────┬────────┘     └─────────────────┘
                                 │
                    ┌────────────┼────────────┐
                    ▼            ▼            ▼
              ┌─────────┐  ┌─────────┐  ┌─────────┐
              │  Redis  │  │ Celery  │  │   FCM   │
              └─────────┘  └─────────┘  └─────────┘
```

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- Python 3.11+ (for local development)

### Run with Docker

```bash
# Clone the repository
git clone https://github.com/yourusername/medical-reminder-mvp.git
cd medical-reminder-mvp

# Copy environment file
cp .env.example .env

# Start all services
docker-compose up -d

# Run migrations
docker-compose exec api flask db upgrade

# API is now running at http://localhost:5000
# Swagger docs at http://localhost:5000/api/docs
```

### Local Development

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up environment
export DATABASE_URL=postgresql://user:pass@localhost:5432/medreminder
export REDIS_URL=redis://localhost:6379/0

# Run migrations
flask db upgrade

# Start development server
flask run --debug
```

## 📚 API Documentation

Once running, visit `/api/docs` for interactive Swagger documentation.

### Key Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/auth/register` | Register new user |
| POST | `/api/v1/auth/login` | Login |
| GET | `/api/v1/reminders` | List reminders (filterable) |
| POST | `/api/v1/reminders` | Create reminder |
| POST | `/api/v1/reminders/:id/schedule` | Mark as scheduled |
| POST | `/api/v1/reminders/:id/snooze` | Snooze reminder |

## 🧪 Testing

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=app --cov-report=html

# Run specific test file
pytest tests/test_reminders.py -v
```

## 📁 Project Structure

```
backend/
├── app/
│   ├── __init__.py          # App factory
│   ├── config.py             # Configuration
│   ├── models/               # SQLAlchemy models
│   ├── api/                  # API endpoints
│   ├── services/             # Business logic
│   ├── tasks/                # Celery tasks
│   └── utils/                # Helpers
├── migrations/               # Alembic migrations
├── tests/                    # Test suite
├── Dockerfile
└── requirements.txt
```

## 🔧 Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | - |
| `REDIS_URL` | Redis connection string | - |
| `JWT_SECRET_KEY` | Secret for JWT signing | - |
| `FCM_SERVER_KEY` | Firebase Cloud Messaging key | - |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID | - |
| `GOOGLE_CLIENT_SECRET` | Google OAuth secret | - |

## 🗺️ Roadmap

- [x] User authentication
- [x] Medical reminder CRUD
- [x] Recurring notifications
- [x] Google Calendar integration
- [ ] Multi-language support
- [ ] PDF visit summary parsing
- [ ] Family member management
- [ ] Web application

## 📄 Documentation

- [Product Requirements (PRD)](docs/PRD.md)
- [Technical Design (TDD)](docs/TDD.md)

## 🤝 Contributing

Contributions are welcome! Please read the contributing guidelines first.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Made with ❤️ for better healthcare management
</p>
