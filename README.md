### Nemo v4.2

Nemo is a campus Lost and Found application built using Python and Flask. It helps students report items they have lost or found on campus. Users can search for items, view possible matches and send messages to the person who reported an item. It makes finding lost belongings easier.

## Table of Contents

- [Features](#features)
- [Setup and Installation](#setup-and-installation)
- [Settings](#settings)
- [Project Structure](#project-structure)
- [How to Use Nemo](#how-to-use-nemo)
- [Testing](#testing)
- [Database](#database)
- [FAQ](#faq)
- [Screenshots](#screenshots)
- [Credits](#credits)

## License

See the `LICENSE` file in this repository for licensing information.

## Features

- **Report Lost Items:** Students can report items they have lost by providing the item name, category, location, date and description.
- **Report Found Items:** Students can report items they have found on campus.
- **Search Items:** Users can search for items using keywords.
- **Filter Items:** Users can filter reports by lost or found type and category.
- **Possible Matches:** Nemo automatically finds similar lost and found reports.
- **Send Messages:** Users can send their name, contact details and a message about an item.
- **Secret Code:** People who report an item receive a secret code to view messages and mark the item as returned.
- **Mark as Returned:** Reporters can mark an item as returned using their secret code.
- **Admin Dashboard:** Admins can view, manage and delete item reports.
- **CSV Export:** Admins can download item records as a CSV file.
- **Automatic Hiding:** Old and returned items are removed from the public listings.

## Setup and Installation

Follow these steps to run Nemo on your laptop.

### Requirements

- Python (must be installed)
- pip (Python package installer)

### 1. Download the Project

Download the project from GitHub and extract the ZIP file. Open the extracted `nemo` folder in VS Code.

### 2. Create a Virtual Environment

Open the terminal in the project folder and run:

```bash
python -m venv venv
```

Activate it on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

For macOS/Linux:
```
source venv/bin/activate

### 3. Install the Required Packages

Run:

```bash
python -m pip install -r requirements.txt
```

### 4. Create the Environment File

Copy `.env.example` and rename the copy to `.env`.

Open `.env` and add your own values for `SECRET_KEY` and `ADMIN_PIN`. You can keep the default values for `PORT` and `HIDE_AFTER_DAYS` while testing locally.

### 5. Create the Database

To create the database and add sample items, run:

```bash
python setup_db.py --sample
```

### 6. Start Nemo

Run:

```bash
python run.py
```

Open this address in your browser:

```text
http://127.0.0.1:5050
```

Nemo should now be running on your laptop.

To stop the application, press `Ctrl + C` in the terminal.


## Settings

Nemo uses a `.env` file to store its settings. Create this file by copying `.env.example` and renaming the copy to `.env`.

The following settings are available:

| Setting | Description | Default |
|---|---|---|
| `SECRET_KEY` | Used by Flask to protect session data. | No default; required |
| `ADMIN_PIN` | PIN used to access the admin section. | No default; required |
| `PORT` | Sets the port number on which Nemo runs. | `5050` |
| `HIDE_AFTER_DAYS` | Sets how many days a report stays visible in the public listings. | `30` |

### Important points to note

- `SECRET_KEY` and `ADMIN_PIN` must be set before starting Nemo.
- You can change `PORT` if port 5050 is already being used.
- You can change `HIDE_AFTER_DAYS` to control when older reports are hidden.
- Keep your `.env` file private. Do not upload it to GitHub.

## Project Structure

The project is organised into the following files and folders:

```text
nemo/
│
├── app/
│   ├── static/
│   │   └── style.css
│   ├── templates/
│   │   ├── _card.html
│   │   ├── admin.html
│   │   ├── admin_login.html
│   │   ├── base.html
│   │   ├── index.html
│   │   ├── item.html
│   │   ├── manage.html
│   │   ├── report.html
│   │   └── reported.html
│   ├── __init__.py
│   ├── admin.py
│   ├── db.py
│   ├── items.py
│   ├── matcher.py
│   └── schema.sql
│
├── data/
│   └── sample_items.csv
│
├── screenshots/
│   ├── homepage.png
│   └── report-form.png
│
├── tests/
│   └── test_app.py
│
├── .env.example
├── .gitignore
├── requirements.txt
├── run.py
├── setup_db.py
└── README.md
```

### Main Files and Their Uses

| File or Folder | Purpose |
|---|---|
| `app/` | Contains the main application code. |
| `static/` | Stores CSS files used for styling the website. |
| `templates/` | Contains HTML templates for the website pages. |
| `__init__.py` | Creates and configures the Flask application. |
| `admin.py` | Handles admin login and management features. |
| `db.py` | Handles database connections and operations. |
| `items.py` | Handles lost and found item reports, searches and claims. |
| `matcher.py` | Finds possible matches between lost and found reports. |
| `schema.sql` | Defines the database tables. |
| `data/` | Contains sample data for testing. |
| `tests/` | Contains automated tests for the application. |
| `.env.example` | Provides an example of the required environment settings. |
| `.gitignore` | Lists files Git should ignore. |
| `requirements.txt` | Lists the Python packages needed by Nemo. |
| `run.py` | Starts the Flask application. |
| `setup_db.py` | Creates the database and can add sample items. |
| `README.md` | Explains the project and how to run it. |

## How to Use Nemo

1. Open Nemo in your web browser.
2. Use the search bar to find a lost or found item.
3. Use the filters to view items by type or category.
4. Click **I lost something** to report a lost item.
5. Click **I found something** to report a found item.
6. Fill in the required details and submit the form.
7. After submitting, you will receive a secret code. Keep it safe.
8. Other users can send messages through the item's details page if they think the item belongs to them.
9. Use your secret code to view messages and mark your item as returned.


## Testing

Nemo includes automated tests to check important application features.

To run the tests, use:

```bash
python -m unittest discover -s tests
```

The tests check item reporting, validation, possible matches, privacy of information, and admin access.

## Database

Nemo uses SQLite to store lost and found item reports and claim messages.

The database file is created locally on your laptop when you run `setup_db.py`.

You do not need a cloud database to run Nemo locally.

## FAQ

**Can I use Nemo without an internet connection?**

Yes. After installing the required packages and setting up the database, Nemo can run locally on your laptop.

**How does the matching work?**

Nemo compares words in the titles and descriptions of lost and found reports. It also checks whether the locations match to find possible matches.

**Can I access the admin page?**

Yes. Admins can log in using the PIN configured in the `.env` file. The admin page allows them to view, manage and delete reports.

**What happens when an item is returned?**

The reporter can use their secret code to mark the item as returned. It will then disappear from the public listings.


## Screenshots

### 1. Home Page

The home page displays lost and found items. Users can search and filter reports by type and category.

![Nemo Home Page](screenshots/homepage.png)

### 2. Report Form

Users can submit details about an item they have lost or found using the report form.

![Nemo Report Form](screenshots/report-form.png)

## Credits

Made by the Nemo team in 2019.

This project was created to make reporting and finding lost belongings on campus easier.
