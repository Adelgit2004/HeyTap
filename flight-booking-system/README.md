# HeyTap — Flight Booking System

Module folder structure following `../assest/techStack.md`, `../assest/complete_skill.md`, and `../requirements/admin_flight_requirements.md`.

## Tech Stack
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Backend:** Python 3, Flask (Blueprints)
- **Storage:** JSON files via `backend/storage/json_store.py` (with locking, atomic replace, and backups)
- **Export:** Python standard library `csv` module

## Structure
- `frontend/` — Semantic HTML pages, CSS design tokens/styles, and modular ES6 JavaScript
- `backend/` — Flask app, config, routes, services, models, JSON storage, CSV exports, middleware, and utils
- `tests/` — Automated tests for the flight booking module
