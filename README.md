# Nemo

## Description

Nemo is a lost and found website for our college campus. Students can post things they lost or found, search the posts and send a message if they think an item is theirs. It is built with Python Flask and SQLite.

## Features

- Home page shows lost and found items that are not returned yet, and how many items have been returned.
- You can search items by keyword and filter them by type or category.
- To report an item, click "I lost something" or "I found something", fill the form and submit. After submitting you get a secret code which is shown only once, so write it down.
- Click on an item to see its details and possible matches.
- Anyone can send a message about an item from its page. Only the person with the secret code can read it.
- Enter the secret code on the item page to read messages and mark the item as returned.
- Admin link is at the bottom of the page. Log in with `ADMIN_PIN` to see all items, delete items and download the items as CSV.
- `/api/items` returns public items as JSON.

## Setup Steps

These are the commands I used on my laptop which has Fedora KDE Plasma. On other operating systems they may be different (for example, on Windows the activate command is `.venv\Scripts\activate`).

1. Check Python 3 and Git are installed:

   ```bash
   python3 --version
   git --version
   ```

   If they are not installed, install them first. On Fedora I would run `sudo dnf install python3 git`. Otherwise download Python from [python.org](https://www.python.org/downloads/) and Git from [git-scm.com](https://git-scm.com/downloads).

2. Clone the repo and go inside:

   ```bash
   git clone https://github.com/prajwal-idk007/nemo.git
   cd nemo
   ```

3. Create a virtual environment and activate it:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

4. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

5. Copy `.env.example` to `.env` and change `SECRET_KEY` and `ADMIN_PIN` inside it:

   ```bash
   cp .env.example .env
   ```

6. Create the database:

   ```bash
   python3 setup_db.py --sample
   ```

   This creates `nemo.db` with sample items from `data/sample_items.csv`. If you run `python3 setup_db.py` without `--sample`, the database will be empty.

7. Start the app:

   ```bash
   python3 run.py
   ```

   Open `http://127.0.0.1:5050` in the browser. Admin page is at `http://127.0.0.1:5050/admin`.

## Settings

| Setting | Default value | What it does |
|---|---|---|
| `SECRET_KEY` | `change-this-to-a-long-random-text` | Flask uses this to sign the session cookie. Change it to a long random text. |
| `ADMIN_PIN` | `change-this-pin` | PIN for the admin login page. Change it to your own PIN. |
| `PORT` | `5050` | Port on which the app runs locally. |
| `HIDE_AFTER_DAYS` | `30` | Items that are not returned are hidden from the home page after this many days. They are not deleted from the database. |

## Project Structure

```text
app/
  __init__.py       creates the Flask app
  items.py          home, report, item and manage routes + API
  admin.py          admin login, item list, delete and CSV export
  db.py             database connection and add item
  matcher.py        possible matches logic
  schema.sql        items and claims tables
  templates/        HTML pages
  static/style.css  CSS
data/
  sample_items.csv  sample data for setup_db.py
tests/
  test_app.py       tests for the main features
screenshots/        screenshots for this README
run.py              starts the website
setup_db.py         creates nemo.db
requirements.txt    Python packages
.env.example        example .env file
```

`nemo.db` and `.env` are created on your machine and are not uploaded to Git.

## Screenshots

![Nemo home page](./screenshots/home.png)

![Report an item form](./screenshots/report.png)

![Secret code after reporting](./screenshots/secret-code.png)
