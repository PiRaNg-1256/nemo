### Nemo 
## Description
Nemo is a campus lost-and-found web application. It is for students and staff on a campus who want to report lost or found items, search recent lost and found , send messages to reporters, and manage returned items.

# Table of contents

Description
Features
Setup steps
Settings
How to use 
Project structure
License
Testing
Credits

## License

It is released under the MIT License (Copyright 2026 Sahyadri Open Source Community (SOSC)).

#### FEATURES

-It runs locally with SQLite storage and requires no user accounts for regular visitors.
-it is free
- we can see lost and found items on the home page, along with a count of how many items have been returned.
- Search items by keyword like title, description, and place and filter by type (lost or found) and category such as Electronics, ID and cards, Keys, Books and notes, Bags, Clothing, Other.
- Report a lost or found item with its details and your phone or email; the report goes live immediately with no login needed.
- Keep contact details private—only the admin can see a reporter's phone or email, and it is never shown publicly.
- Get a secret code after submitting a report to view messages about your item.
- Mark an item as returned using the secret code, which hides it from the home page, matches, and API.
- Automatically hide open items older than the configured number of days such as 30 or any.
- Use the PIN-protected admin panel to view all items and reporter contacts or email,gmail delete items along with their messages, and download all items as a CSV file.

## How to install(Setup steps)

1. Install Python 3 on your laptop (it already includes SQLite and venv).
2. Download or clone this project folder and open a terminal inside it.
3. Create a virtual environment:
   - Windows: python -m venv venv
   - macOS / Linux: python3 -m venv venv
4. Turn on the virtual environment:
   - Windows (PowerShell): venv\Scripts\Activate.ps1
   - macOS / Linux: source venv/bin/activate
5. Install the required packages: pip install -r requirements.txt
6. Make a copy of .env.example and name it .env:
   - Windows (PowerShell): Copy-Item .env.example .env
   - macOS / Linux: cp .env.example .env
7. Open .env and replace the placeholder text for SECRET_KEY (any long random text) and ADMIN_PIN (a PIN you choose for the admin page).
8. Create the database:
   - Empty database: python setup_db.py
   - Database with 11 sample items: python setup_db.py --sample
   - To wipe and start over later, add --reset.
9. Run the app: python run.py
10. Open http://127.0.0.1:5050 in your browser.

### Settings

Copy .env.example to .env and set these values (the app wont start if SECRET_KEY or ADMIN_PIN is missing)

- SECRET_KEY — Required, no default. A long random text used by Flask to sign session cookies (keeps the admin logged in). Keep it private and never push .env to GitHub.
- ADMIN_PIN — Required, no default. The PIN used to log in to the admin page (/admin).
- PORT — Optional, default 5050. The port number on 127.0.0.1 where the app runs.
- HIDE_AFTER_DAYS — Optional, default 30. Number of days after an item is reported before it is hidden from the home page, possible matches, and API.

# HOW TO USE

1. Open http://127.0.0.1:5050 to browse, search, and filter open lost and found items (no account needed).
2. Click I lost something or I found something, fill in the item details and your phone or email, and submit. The report goes live immediately.
3. Save the secret code shown on the confirmation page. It is displayed only once and is not emailed.
4. Anyone can open an item page and send a message under Is this yours? or Did you find this?.
5. If you reported the item, enter your secret code under Did you report this? to read messages and click Mark as returned once it is handed back.
6. If an item disappears from the home page, it was marked as returned, is older than HIDE_AFTER_DAYS, or was deleted by the admin.
7. To manage all items or download them as a CSV file, open /admin and log in with ADMIN_PIN.



## Project structure

- run.py — Starts the app after checking .env settings and the database.
- setup_db.py — Creates nemo.db (use --sample for sample items, --reset to start fresh).
- requirements.txt — Lists the required Python packages (Flask and python-dotenv).
- .env.example — Example file showing the settings to put in .env.
- .gitignore — Keeps .env, nemo.db, venv, and cache files out of Git.
- LICENSE — MIT License file.
- app/ — Main application code:
  - app/__init__.py — Sets up and configures the Flask app.
  - app/db.py — Connects to SQLite, creates tables, and adds items.
  - app/schema.sql — Defines the items and claims database tables.
  - app/items.py — Handles browsing, reporting, messages, secret codes, and the JSON API.
  - app/matcher.py — Finds up to 3 possible matching lost/found items.
  - app/admin.py — Handles admin login, viewing, deleting items, and CSV export.
  - app/templates/ — HTML pages for the website.
  - app/static/style.css — Website styling.
- data/sample_items.csv — 11 sample lost and found items for testing.
- tests/test_app.py — 6 automated tests for the app.
  
## Testing

There are 6 test cases they are :-
1. Reporting, messages, and returning: checks valid reports get a secret code, messages stay private, wrong codes are blocked, and returned items are hidden.
2. Bad reports rejected: checks blank titles, wrong types, invalid categories, future dates, and bad dates return an error.
3. Old items hidden: checks items older than 30 days do not appear on the home page.
4. Possible matches: checks similar opposite-type items are suggested and unrelated items are not.
5. API privacy: checks GET /api/items filters correctly and hides emails and secret codes.
6. Admin security: checks the admin PIN is required, CSV export blocks spreadsheet formulas, and deleted items return 404.
## Screenshots

upper half home page :- <img width="959" height="539" alt="Screenshot 2026-12-25 230317" src="https://github.com/user-attachments/assets/d7d96504-d773-4161-b518-c7c53e2248cb" />

lower half home page :- <img width="954" height="536" alt="Screenshot 2026-12-25 230457" src="https://github.com/user-attachments/assets/e370b260-1eeb-4f63-b885-56b2feea3386" />

admin page:- <img width="951" height="534" alt="Screenshot 2026-12-25 231222" src="https://github.com/user-attachments/assets/3ab1a974-a31a-4eae-a3c1-df4a087e1056" />

## Credits

Copyright (c) 2026 Sahyadri Open Source Community (SOSC)..
