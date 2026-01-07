# Project01 — Simple Django Learning Project

## Overview

* **Purpose**: A small Django project for learning Django fundamentals: apps, views, templates, models, migrations, and routing.
* **Stack**: Python + Django, using SQLite (`db.sqlite3`) for local development.
* **App**: `myapp` contains example views and templates including `home` and `todos`.

---

## Repository Layout (Important Files)

```text
ProjectDir/
├─ manage.py            # Django CLI: run server, migrations, tests, shell
├─ db.sqlite3           # Default local SQLite database
├─ ProjectDir/
│  ├─ settings.py       # Core configuration: INSTALLED_APPS, DATABASES, TEMPLATES, DEBUG, ALLOWED_HOSTS
│  ├─ urls.py           # Root URL configuration; includes app routes
│  ├─ wsgi.py           # WSGI entry point
│  └─ asgi.py           # ASGI entry point
└─ myapp/
   ├─ models.py         # Data models (see migrations for schema)
   ├─ views.py          # Request handlers (views)
   ├─ urls.py           # App-level URL patterns
   ├─ admin.py          # Admin registrations
   ├─ apps.py           # App configuration
   ├─ tests.py          # Unit tests
   └─ templates/
      ├─ base.html      # Base layout with template inheritance
      ├─ home.html      # Home page template
      └─ todos.html     # Todos page template
```

---

## Key Learning Areas / What to Inspect

### 1. Request → View → Template Flow

* Open `myapp/views.py`
* See how views process requests and render templates
* Inspect templates to understand context variables and inheritance

### 2. Models & Migrations

* Edit `myapp/models.py`
* Run:

  ```bash
  python manage.py makemigrations
  python manage.py migrate
  ```
* Learn Django ORM basics and schema evolution

### 3. Settings Configuration

* Review `ProjectDir/settings.py`
* Focus on:

  * `INSTALLED_APPS`
  * `DATABASES`
  * `TEMPLATES`
  * `DEBUG` and `ALLOWED_HOSTS`

### 4. URL Routing

* Inspect `ProjectDir/urls.py`
* Inspect `myapp/urls.py`
* Understand how URL patterns are included and resolved

### 5. Testing

* Add tests in `myapp/tests.py`
* Run:

  ```bash
  python manage.py test
  ```
* Practice test-driven development basics

---

## How to Run (Local Development)

### 1. Activate Virtual Environment (`django_venv`)

**PowerShell**:

```powershell
& "c:\Users\FQ467WA\OneDrive - EY\Documents\Learning\Django\django_venv\Scripts\Activate.ps1"
```

**CMD**:

```cmd
c:\Users\FQ467WA\OneDrive - EY\Documents\Learning\Django\django_venv\Scripts\activate.bat
```

### 2. Install Dependencies

```bash
pip install -r Project01/requirements.txt
```

### 3. Apply Migrations and Run Server

```bash
python manage.py migrate
python manage.py runserver
```

### 4. Open in Browser

* [http://127.0.0.1:8000/](http://127.0.0.1:8000/)

---

## Suggested Next Exercises

* Add a simple model and create migrations
* Pass data from a view to a template and render a list
* Register a model in `admin.py` and explore the admin site
* Write unit tests in `myapp/tests.py`

---

## Notes

* This project is intentionally small and designed for hands-on learning
* Experiment by editing `myapp` files and reloading the development server

---

**Created on**: 2026-01-07
