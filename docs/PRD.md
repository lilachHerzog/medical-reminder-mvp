# Medical Reminder App - PRD
## Product Requirements Document

**Version:** 2.0  
**Date:** 2026-02-08  
**Status:** Draft

---

## 1. Problem Statement

### The Problem
People forget to schedule medical appointments when they can't book them immediately. In most healthcare systems, appointments only open 3 months in advance, but doctors recommend follow-ups in 6 months, a year, or longer. The result: people forget to schedule and miss important check-ups.

### Examples
- **Dentist** - Annual visit, but can't book a year ahead
- **Breast surgeon** - Annual follow-up, appointments open only 3 months ahead
- **Neurologist** - Follow-up every 6 months, with prerequisite tests (blood work, EEG)

### The Solution
An app that reminds users to schedule appointments at the right time and tracks their medical visit history.

---

## 2. Terminology

| Term | Definition |
|------|------------|
| **MedicalReminder** | A tracking record for a future medical visit that needs to be scheduled. Not an appointment itself, but a reminder to schedule one. |
| **Appointment** | An actual scheduled visit with a specific date and time. |
| **PreRequisite** | A task that must be completed before an appointment (blood test, EEG, etc.) |
| **Specialty** | Type of medical care (Dentist, Neurologist, etc.) |

---

## 3. Target Users

### Primary Persona: The Busy Patient

| Attribute | Description |
|-----------|-------------|
| **Age** | 25-65 |
| **Characteristics** | Busy, manages multiple medical follow-ups for self and/or family |
| **Need** | Not to forget important appointments, especially those that can't be booked immediately |
| **Pain Points** | Forgets to schedule, doesn't remember when last visit was, doesn't know when next one should be |

### Secondary Persona: The Caregiver Parent

| Attribute | Description |
|-----------|-------------|
| **Characteristics** | Manages appointments for children/elderly parents |
| **Need** | Track follow-ups for multiple people |
| **Pain Points** | Confusion between different people's schedules |

---

## 4. User Stories

### MVP (Must Have)

| ID | As a... | I want to... | So that... |
|----|---------|--------------|------------|
| US-1 | User | Sign up and log in | My data is secure and saved |
| US-2 | User | Add a new medical reminder with a recommended timeframe (e.g., "in 1 year") | I can track when I need to schedule my next visit |
| US-3 | User | Configure my reminder preferences (lead time, frequency, preferred time of day) | Notifications match my schedule and habits |
| US-4 | User | Receive recurring push notifications until I take action | I'm persistently reminded until I schedule |
| US-5 | User | Mark "I scheduled it" with the actual appointment date | The app tracks my confirmed visit |
| US-6 | User | Mark "Remind me again in X time" if I haven't scheduled | I get another reminder later |
| US-7 | User | See all my medical reminders (pending, scheduled, history) | I understand my full medical picture |
| US-8 | User | Filter my history by specialty/doctor type | I can see when I visited a specific doctor and when the next visit should be |
| US-9 | User | Add a checklist of pre-requisites for a reminder | I know what needs to be done before the appointment |
| US-10 | User | Sync scheduled appointments with Google Calendar | My appointments appear in my calendar |
| US-11 | User | Receive a notification after an appointment asking about next follow-up | I don't forget to log my next required visit |

### V2 (Nice to Have)

| ID | As a... | I want to... | So that... |
|----|---------|--------------|------------|
| US-12 | User | Get separate reminders for each pre-requisite task | I complete everything on time |
| US-13 | User | Upload a PDF visit summary | The app extracts recommendations automatically |
| US-14 | User | Manage family members' medical reminders | Everything is in one place |
| US-15 | User | Log in via my HMO (Clalit, Maccabi, etc.) | Easier authentication |
| US-16 | User | Use the app in multiple languages | Accessibility for all |

---

## 5. Features - MVP

### 5.1 Authentication
- Sign up with email + password
- Login
- Forgot password
- (Optional) Google/Apple sign-in

> [!NOTE]
> HMO-based authentication (OAuth with Clalit, Maccabi, etc.) requires agreements with health organizations - planned for V2.

### 5.2 User Profile
| Field | Type | Required | Notes |
|-------|------|----------|-------|
| Email | String | ✓ | For login |
| Name | String | ✓ | |
| Age/Birth Date | Date | ✓ | For age-specific recommendations |
| Gender | Enum | ✓ | Male/Female/Other - affects recommended check-ups |
| HMO | Enum | ✗ | Clalit/Maccabi/Meuhedet/Leumit/Other |

#### Notification Preferences (in User Profile)
| Setting | Options | Default |
|---------|---------|---------|
| Preferred time | Hour selection | 09:00 |
| Reminder frequency | Daily / Every 2 days / Weekly | Weekly |
| Post-appointment follow-up | On/Off | On |

### 5.3 Medical Reminder Management

#### Adding a New Medical Reminder
| Field | Type | Required | Notes |
|-------|------|----------|-------|
| Specialty | Select/Free text | ✓ | Predefined list + option to add custom |
| Doctor name | String | ✗ | Specific doctor if relevant |
| Last visit date | Date | ✗ | If there was one |
| Next visit timeframe | "in X months" or date range | ✓ | When the visit should happen |
| Reminder lead time | Number (months/weeks) | ✓ | Default: 3 months before |
| Pre-requisites | Checklist | ✗ | Things to do before (blood test, EEG, etc.) |
| Notes | Text | ✗ | |

#### Medical Reminder Statuses
```
[Waiting] → [Time to Schedule] → [Scheduled] → [Completed] → [Waiting]
                   ↓
             [Snoozed]
                   ↓
              [Cancelled]
```

#### Actions
- **"I scheduled it"** - Enter actual appointment date → syncs to Google Calendar
- **"Remind me again in X"** - Snooze the reminder
- **"Completed"** - Mark visit done, prompted to enter next follow-up

### 5.4 Pre-requisites Checklist (MVP - Simple Version)

For each medical reminder, user can add tasks to do before:
- Blood test
- EEG
- Ultrasound
- Other (free text)

Each item has:
- Description
- Checkbox (done/not done)

> [!IMPORTANT]
> In MVP, this is a simple checklist without separate reminders.  
> V2 will add: timing for each task, separate notifications, scheduling status.

### 5.5 Notifications

| Type | When | Content |
|------|------|---------|
| Time to schedule | Lead time before target date | "Time to schedule your [specialty] visit" |
| Recurring reminder | Based on frequency setting | "Reminder: Still need to schedule [specialty]" |
| Post-appointment | Evening of appointment day | "How was your visit? When is your next follow-up?" |

#### Post-Appointment Notification Flow
```
[Push: "You visited Dr. X today. When is your next follow-up?"]
    → Options:
        A) Enter next follow-up timing → Creates new MedicalReminder
        B) "No follow-up needed" → Marks as complete, no new reminder
        C) "Remind me tomorrow" → Snooze this prompt
```

### 5.6 Google Calendar Integration

When user marks "I scheduled it":
- Prompt to add to Google Calendar
- Creates calendar event with:
  - Appointment title (Specialty + Doctor name)
  - Date/time
  - Notes from the medical reminder

### 5.7 History & Filtering

List views:
- **Action Required** - Reminders needing attention
- **Upcoming** - Scheduled appointments
- **History** - Completed visits

Filters:
- By specialty
- By doctor name
- By date range
- By status

---

## 6. User Flows

### Flow 1: Adding First Medical Reminder

```
[Open app] 
    → [Sign up/Login]
    → [Empty home screen - "Add your first reminder"]
    → [Add reminder form]
        → Select specialty (e.g., "Dentist")
        → Optionally enter doctor name
        → Enter timeframe: "in 12 months"
        → Set reminder lead time (default: 3 months before)
        → Add pre-requisites if any
    → [Save]
    → [Dashboard shows new reminder]
```

### Flow 2: Receiving Reminder and Scheduling

```
[Push: "Time to schedule your dentist visit"]
    → [Open app]
    → [Reminder details screen]
    → Choice:
        A) [Tap "I scheduled it"]
            → [Enter appointment date/time]
            → [Add to Google Calendar?]
            → [Save - status: "Scheduled"]
        B) [Tap "Remind me later"]
            → [Select: 1 day / 3 days / 1 week / custom]
            → [Save - snoozed]
```

### Flow 3: After the Visit

```
[Evening push: "How was your dentist visit? When is your next one?"]
    → [Open app]
    → Choice:
        A) [Enter "in 6 months"] → New MedicalReminder created
        B) ["No follow-up needed"] → Complete, no new reminder
        C) ["Remind me tomorrow"] → Snooze prompt
```

### Flow 4: Viewing History by Specialty

```
[Open app]
    → [Go to History]
    → [Filter by: "Neurologist"]
    → [See all neurologist visits: dates, notes, next scheduled]
```

---

## 7. Data Model

### User
```
- id: UUID (PK)
- email: String (unique)
- password_hash: String
- name: String
- birth_date: Date
- gender: Enum (male, female, other)
- hmo: Enum (clalit, maccabi, meuhedet, leumit, other, null)
- preferred_reminder_time: Time (default: 09:00)
- reminder_frequency: Enum (daily, every_2_days, weekly)
- post_appointment_reminder: Boolean (default: true)
- created_at: Timestamp
- updated_at: Timestamp
```

### Specialty
```
- id: UUID (PK)
- name: String
- name_he: String (Hebrew name)
- default_interval_months: Int
- gender_specific: Enum (all, female, male)
- min_age: Int (nullable)
- is_system: Boolean
- user_id: UUID (FK, nullable - for custom specialties)
```

### MedicalReminder
```
- id: UUID (PK)
- user_id: UUID (FK)
- specialty_id: UUID (FK)
- doctor_name: String (nullable)
- status: Enum (waiting, reminder_sent, snoozed, scheduled, completed, cancelled)
- target_date: Date (when visit should happen)
- reminder_lead_days: Int
- scheduled_date: DateTime (nullable)
- completed_date: Date (nullable)
- snooze_until: Date (nullable)
- notes: Text (nullable)
- google_calendar_event_id: String (nullable)
- created_at: Timestamp
- updated_at: Timestamp
```

### PreRequisite
```
- id: UUID (PK)
- medical_reminder_id: UUID (FK)
- description: String
- is_completed: Boolean (default: false)
- completed_at: Timestamp (nullable)
```

### Notification
```
- id: UUID (PK)
- medical_reminder_id: UUID (FK)
- type: Enum (schedule_reminder, recurring, post_appointment)
- scheduled_for: Timestamp
- sent_at: Timestamp (nullable)
- status: Enum (pending, sent, failed, snoozed)
```

---

## 8. Predefined Specialties

| Specialty | Hebrew | Default Interval | Gender | Min Age |
|-----------|--------|------------------|--------|---------|
| Dentist | רופא שיניים | 12 months | All | - |
| Family Doctor | רופא משפחה | 12 months | All | - |
| Gynecologist | גניקולוג | 12 months | Female | - |
| Ophthalmologist | רופא עיניים | 12 months | All | - |
| Dermatologist | דרמטולוג | 12 months | All | - |
| Breast Surgeon | כירורג שד | 12 months | Female | - |
| Mammography | ממוגרפיה | 24 months | Female | 40 |
| Cardiologist | קרדיולוג | 12 months | All | - |
| Neurologist | נוירולוג | 6 months | All | - |
| Endocrinologist | אנדוקרינולוג | 6 months | All | - |
| Colonoscopy | קולונוסקופיה | 60 months | All | 50 |
| Orthopedist | אורתופד | As needed | All | - |
| Urologist | אורולוג | 12 months | Male | 50 |
| Physiotherapy | פיזיותרפיה | As needed | All | - |

---

## 9. Technical Overview

### Stack
- **Backend**: Python + Flask
- **Database**: PostgreSQL
- **Background Jobs**: Celery + Redis
- **Push Notifications**: Firebase Cloud Messaging
- **Containerization**: Docker
- **Cloud**: AWS / Railway / Render

### Key Integrations
- Google Calendar API
- Firebase Cloud Messaging
- (V2) PDF parsing with OCR/AI

---

## 10. MVP Scope Summary

### ✅ In Scope
- Email/password authentication
- Add, edit, delete medical reminders
- Specialty + optional doctor name
- Recurring push notifications (configurable frequency)
- Preferred notification time
- Snooze ("remind me later") functionality
- Post-appointment follow-up notification
- Pre-requisites checklist (simple)
- Google Calendar sync
- History with filtering by specialty
- User profile: age, gender, HMO
- Mobile app (iOS/Android) - basic UI
- Hebrew language UI

### ❌ Out of Scope (V2)
- Multi-language support
- Separate reminders for pre-requisites
- PDF upload and extraction
- HMO-based authentication
- Family member management
- Web version

---

## 11. Project Goals

> [!NOTE]
> This project serves dual purposes:
> 1. **Solve a real problem** - Help people manage medical follow-ups
> 2. **Portfolio project** - Demonstrate backend development skills

### Backend Skills Demonstrated
- RESTful API design with Flask
- PostgreSQL database with SQLAlchemy ORM
- Database migrations with Alembic
- JWT authentication
- Background job processing (Celery)
- Push notification integration
- Third-party API integration (Google Calendar)
- Docker containerization
- Cloud deployment
- Comprehensive testing (pytest)
- Clean architecture and code organization
- API documentation (OpenAPI/Swagger)
