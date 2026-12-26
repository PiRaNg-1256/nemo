![App Home Screen](screenshot/home.png)
# Nemo

## Description
What Nemo is (a campus lost-and-found web app built with Flask and SQLite) and who it is for.

## Features and Usage
* Browsing, searching, and filtering open lost/found items by type and category on the home page (`/`)
* Reporting a lost or found item (`/report`) and saving the 8-character secret code you get back
* Viewing item details and possible matches (`/items/<id>`)
* Submitting a claim message on an open item (`/items/<id>/claim`)
* Managing an item with its secret code (`/items/<id>/manage`) to view claims or mark it returned
* Public JSON API (`/api/items`)
* PIN-protected admin dashboard (`/admin`) to view claim counts, delete items, and export CSV (`/admin/export.csv`)

## Setup (from a fresh laptop)
1. Clone the repository and enter the folder
2. Create and activate a virtual environment (`.venv`)
3. Install dependencies (`pip install -r requirements.txt`)
4. Copy `.env.example` to `.env` and fill in `SECRET_KEY` and `ADMIN_PIN`
5. Create the database (`python3 setup_db.py --sample` for sample items, or without `--sample` for an empty database; `--reset` to rebuild it)
6. Run the app (`python3 run.py`) and open `http://127.0.0.1:5050`

## Settings (`.env`)
* `SECRET_KEY` (required): used by Flask to sign sessions
* `ADMIN_PIN` (required): PIN to log into `/admin`
* `PORT` (optional, default `5050`): port the local server runs on
* `HIDE_AFTER_DAYS` (optional, default `30`): hides open items reported longer ago than this

## Project Structure
Briefly list the main files/folders (`run.py`, `setup_db.py`, `requirements.txt`, `.env.example`, `app/`, `app/templates/`, `app/static/`, `data/sample_items.csv`, `tests/test_app.py`).

## Screenshots
![App Home Screen](screenshot/home.png)