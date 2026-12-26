# Nemo

Nemo is a web-based Lost and Found application built using Python and Flask. It helps users report lost or found items, search for reported items, identify possible matches, and submit claims to recover their belongings.

The application uses SQLite to store item reports and claims.

## Table of Contents

- [Features](#features)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation and Setup](#installation-and-setup)
- [Configuration](#configuration)
- [How to Use](#how-to-use)
- [Admin Dashboard](#admin-dashboard)
- [API](#api)
- [How Matching Works](#how-matching-works)
- [Database](#database)

## Features

- Report lost and found items.
- Browse available lost and found reports.
- Search items using keywords.
- Filter items by type and category.
- View detailed information about reported items.
- Automatically identify possible matches between lost and found items.
- Submit claims for reported items.
- Manage an item using its secret code.
- Mark items as returned.
- Admin login protected by a PIN.
- View and manage reported items through the admin dashboard.
- Delete item records.
- Export item records as a CSV file.
- JSON API for retrieving public item information.
- Automatically hide older reports based on the configured number of days.

## Technologies Used

- **Python:** Main programming language.
- **Flask:** Web application framework.
- **SQLite:** Database management system.
- **HTML and Jinja2:** Web pages and templates.
- **CSS:** Styling.
- **python-dotenv:** Loading environment variables.

## Project Structure

```text
nemo/
│
├── app/
│   ├── __init__.py
│   ├── admin.py
│   ├── db.py
│   ├── items.py
│   ├── matcher.py
│   ├── schema.sql
│   │
│   └── templates/
│       ├── _card.html
│       ├── admin_login.html
│       ├── admin.html
│       ├── base.html
│       ├── index.html
│       ├── item.html
│       ├── manage.html
│       ├── report.html
│       └── reported.html
│
├── data/
│   └── sample_items.csv
│
├── requirements.txt
├── .env.example
├── .gitignore
├── run.py
├── setup_db.py
└── README.md
```

## Requirements

Before installing Nemo, make sure you have:

- Python 3.10 or later.
- pip (Python package installer).
- Git (to clone the repository).

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/PiRaNg-1256/nemo.git
cd nemo
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the virtual environment

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Linux/macOS:**

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Configure environment variables

Create a file named `.env` in the project root directory.

Add the following settings:

```env
SECRET_KEY=your-secret-key
ADMIN_PIN=your-admin-pin
PORT=5050
HIDE_AFTER_DAYS=30
```

Use your own secret key and admin PIN.

### 6. Initialize the database

To create an empty database:

```bash
python setup_db.py
```

To create the database with sample items:

```bash
python setup_db.py --sample
```

If a database already exists and you want to recreate it with sample data:

```bash
python setup_db.py --reset --sample
```

**Note:** The reset option deletes the existing database before creating a new one.

### 7. Run the application

```bash
python run.py
```

Open your browser and visit:

```text
http://127.0.0.1:5050
```

## Configuration

The application uses the following environment variables:

| Variable | Description | Default |
|---|---|---|
| SECRET_KEY | Flask session security key | No default |
| ADMIN_PIN | PIN used for admin authentication | No default |
| PORT | Port used to run the application | 5050 |
| HIDE_AFTER_DAYS | Number of days after which older reports are hidden | 30 |

These settings are loaded from the `.env` file.

## How to Use

1. Open the Nemo homepage.
2. Browse the available lost and found reports.
3. Use the search box to find items using keywords.
4. Apply filters by item type or category.
5. Open an item to view its details.
6. Check the possible matches displayed by the application.
7. Submit a claim if you believe an item belongs to you.
8. Use the item's secret code to manage your report.
9. Mark the item as returned when it has been recovered.

When reporting an item, the application generates a secret code. Keep this code safe because it is required to manage the report.

## Admin Dashboard

The admin dashboard is available at:

```text
http://127.0.0.1:5050/admin
```

The administrator must log in using the PIN configured through `ADMIN_PIN`.

The admin dashboard provides the following functions:

- View all reported items.
- View item and claim information.
- Delete reported items.
- Export item records as a CSV file.
- Log out of the admin session.

## API

Nemo provides a public API endpoint for retrieving item information.

### GET /api/items

Returns item information in JSON format.

The response includes:

- Item ID
- Item type
- Title
- Category
- Location
- Date the item was lost or found
- Description

Example:

```text
http://127.0.0.1:5050/api/items
```

The endpoint returns public item information and does not expose contact details or secret codes.

### Admin CSV Export

```text
http://127.0.0.1:5050/admin/export.csv
```

This endpoint allows an authenticated administrator to download item records in CSV format.

## How Matching Works

Nemo uses a rule-based matching system to identify possible connections between lost and found items.

The matching process:

1. Compares items of opposite types (lost and found).
2. Checks whether both items belong to the same category.
3. Extracts keywords from their titles and descriptions.
4. Compares the shared keywords.
5. Gives additional points when both items have the same location.
6. Displays up to three matching items that meet the minimum matching score.

The system uses keyword comparison rather than artificial intelligence.

## Database

Nemo uses SQLite for storing application data.

The database file is named:

```text
nemo.db
```

It contains two main tables:

- **items:** Stores lost and found item reports.
- **claims:** Stores claims submitted for reported items.

The claims table is connected to the items table through a foreign key. When an item is deleted, its associated claims are also deleted.

## License

Refer to the repository's license file for licensing information.

## Screenshots

### Homepage
![Nemo Homepage](homepage.png) 

### Search Results
![Search Results](search.png)

### Possible Matches
![Possible Matches](matches.png)

### Admin Dashboard
![Admin Dashboard](admin.png)