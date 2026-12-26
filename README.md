# Nemo

## Description
Nemo is a campus lost-and-found web application built with **Flask** and **SQLite**. It helps students report lost or found items, look for possible matches, send claim messages, and lets campus admins manage listings in one place.

## Features and Usage
* **Browse, search, and filter** open lost/found items by keyword, type (`lost` or `found`), and category on the home page (`/`).
* **Report an item** at `/report` (lost or found). After submitting, you receive an **8-character secret code**—save this code so you can manage your post later.
* **View item details and possible matches** at `/items/<id>`.
* **Submit a claim message** on an open item at `/items/<id>/claim`.
* **Manage an item** at `/items/<id>/manage` using its secret code to view submitted claims or mark the item as returned.
* **Public JSON API** at `/api/items` (supports the same `kind`, `category`, and `q` query filters).
* **PIN-protected admin dashboard** at `/admin` to view claim counts, delete items (`/admin/items/<id>/delete`), and export all items as CSV (`/admin/export.csv`).

## Setup (from a fresh laptop)
1. **Clone the repository and enter the folder:**
   ```bash
   git clone https://github.com/PiRaNg-1256/nemo.git
   cd nemo
   ```
2. **Create and activate a virtual environment (`.venv`):**
   * **macOS / Linux:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```
   * **Windows:**
     ```bash
     python -m venv .venv
     .venv\Scripts\activate
     ```
3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Create your `.env` file:**
   Copy `.env.example` to `.env`, then open `.env` and fill in `SECRET_KEY` and `ADMIN_PIN`.
   ```bash
   cp .env.example .env
   ```
5. **Initialize the SQLite database (`nemo.db`):**
   * With sample items (recommended for testing):
     ```bash
     python3 setup_db.py --sample
     ```
   * Empty database:
     ```bash
     python3 setup_db.py
     ```
   * *(To delete and rebuild an existing `nemo.db`, add `--reset`.)*
6. **Start the app:**
   ```bash
   python3 run.py
   ```
   Open **`[http://127.0.0.1:5050](http://127.0.0.1:5050)`** in your browser.

## Settings (`.env`)
* `SECRET_KEY` (required): used by Flask to sign user sessions securely.
* `ADMIN_PIN` (required): PIN used to log into `/admin`.
* `PORT` (optional, default `5050`): port number the local server runs on.
* `HIDE_AFTER_DAYS` (optional, default `30`): hides open items reported longer ago than this number of days.

## Project Structure
* `run.py` — Entry point that loads `.env`, checks required settings and `nemo.db`, and starts the Flask server.
* `setup_db.py` — Creates `nemo.db` and supports `--sample` (load sample data) and `--reset` (rebuild database).
* `requirements.txt` — Python packages needed (`Flask` and `python-dotenv`).
* `.env.example` — Template listing all required and optional environment variables.
* `app/` — Core Flask app (`__init__.py`, `db.py`, `items.py`, `admin.py`, `matcher.py`, `schema.sql`).
* `app/templates/` — HTML templates for all pages.
* `app/static/` — Stylesheets (`style.css`).
* `data/sample_items.csv` — Sample lost/found items loaded by `setup_db.py --sample`.
* `tests/test_app.py` — Automated test suite.

## Screenshots
![App Home Screen](screenshot/home.png)