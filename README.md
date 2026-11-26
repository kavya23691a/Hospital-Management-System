# CarePulse HMS — Hospital Management System (Python Full-Stack)

A complete full-stack **Hospital Management System** built with **Python 3.12**, **Django 5.2**, **SQLite**, **HTML5/CSS3**, and **Vanilla JavaScript**.

## Core Modules & Features

1. **Role-Based Authentication & Portals**
   - **Administrator**: Full hospital oversight, doctor onboarding, department & ward configuration, billing, and Django Admin access.
   - **Doctor**: Personal consultation queue, patient medical history access, digital prescriptions, and automatic appointment completion.
   - **Receptionist**: Patient registration, appointment scheduling/confirmation, inpatient bed admission/discharge, pharmacy updates, and invoice billing.
   - **Patient**: Self-service registration, appointment booking (with dynamic department-to-doctor JS filtering), prescription viewing, and invoice tracking.
2. **Patient Management**: Auto-generated patient IDs (`PAT-1001`), demographics, blood group, allergies, emergency contacts, and unified timeline view.
3. **Doctor & Department Directory**: Department mapping, consultation fees, availability schedules, and search/filtering.
4. **Appointment Scheduling**: Status lifecycle (`Scheduled` -> `Confirmed` -> `Completed` / `Cancelled`) and dynamic AJAX doctor filtering.
5. **Electronic Medical Records (EMR) & Prescriptions**: Vital signs, symptoms, diagnosis, medications, lab test recommendations, and print-ready prescription sheets.
6. **Ward & Bed Management**: Visual bed board across General, ICU, Private, Emergency, and Maternity wards with admit/discharge workflows.
7. **Pharmacy Inventory**: Stock tracking, reorder-level low-stock alerts, and expiry monitoring.
8. **Billing & Invoicing**: Auto-computed invoice totals (`consultation + room + medicine + lab - discount`), payment status tracking, and print-ready receipts.
9. **JSON API Endpoints**: `/api/doctors/` and `/api/stats/`.

## Tech Stack

- **Backend**: Python 3.12, Django 5.2 (MVT Architecture, ORM, Auth, Custom Management Commands)
- **Database**: SQLite (`db.sqlite3` for local development; PostgreSQL-ready via Django `DATABASES`)
- **Frontend**: Django Templates, Responsive Custom CSS3, Vanilla JavaScript (`fetch` API)

## Quick Start

```bash
# 1. Apply database migrations
python manage.py migrate

# 2. Load realistic sample data and demo accounts
python manage.py seed_hms

# 3. Run automated tests
python manage.py test

# 4. Start the development server
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser.

## Demo Login Credentials (Created by `seed_hms`)

| Role | Username | Password |
| :--- | :--- | :--- |
| Administrator | `admin` | `Admin@123` |
| Doctor | `dr_sharma` | `Doctor@123` |
| Receptionist | `reception` | `Staff@123` |
| Patient | `patient1` | `Patient@123` |

