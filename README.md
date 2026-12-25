### Nemo v5

Nemo is a simple lost-and-found website. It is made for students and people on a campus who have lost something or found an item that belongs to someone else. It is build using Flask and local SQLite database

# Table of contents

- [Features](#features)
- [Installation](#how-to-install)
- [Settings](#settings)
- [Screenshots](#screenshots)

## License

This project is under Apache 2.0 license. You have to pay before using it in your own project.

#### FEATURES

- **View and search reports** - Search by a word in the item title, description, or place and filter reports by item type (lost or found) and category.
- **Report a lost or found item**
  1. Select I lost something or I found something in the top menu.
  2. Choose whether the item was lost or found.
  3. Enter the item name, category, place, date, description, and your phone number or email address.
  4. Submit the form.
  5. Nemo displays a secret code. Save this code. It is shown only once.
- **Send a message about an item**
  1. Open an item report.
  2. Fill in your name, phone number or email address, and a message.
  3. Submit the form.
  4. The person who created the report can use their secret code to read messages about that item.
- **Manage your report** -
  1. Open your item report.
  2. Enter the secret code you received when you created it.
  3. View the messages sent about the item.
  4. Select Mark as returned when the item has been returned.
- **Admin page** -
  1. Open /admin/ in your browser.
  2. Enter the admin PIN from your .env file.
  3. View all reports, see the number of messages for each report, delete a report, or download the records as a CSV file.
  4. Select Log out when finished.


## How to install

Requirements: Windows/Linux , Python 3.10 or newer, Flask

1. Check Python is installed

```
python --version
```

2. Install the required python packages

```
python -m pip install -r requirements.txt
```

3. Create a new `.env` file

```
SECRET_KEY=put-a-long-random-secret-here
ADMIN_PIN=choose-your-own-admin-pin
PORT=5050
HIDE_AFTER_DAYS=30
```
> Note : Do not share your real .env file or upload it to GitHub. The .env file contains private settings.

5.Create the database

```
python setup_db.py --sample
```

6. Start Start Nemo / Flask Webserver

```
python run.py
```

7. Open this address in your browser: http://127.0.0.1:5050

### Settings

`.env.example` is only for reference. No need to do anything with it, the app works without any settings.

| Name | Meaning | Example |
|---|---|---|
| SECRET_KEY | Flask uses this value to protect session data, including the admin login session. Use a long, random value | a-long-random-secret
| ADMIN_PIN | The PIN used to sign in to the admin page. Choose a PIN that is not easy to guess | choose-your-own-pin |
| PORT | 	The local port used by the Flask development server. The default in the code is 5050 | 5050 |
| HIDE_AFTER_DAYS | Reports older than this number of days are hidden from the home page and JSON API. The default in the code is 30 | 30 |

## Project structure

```
nemo-main/
├── app/
│   ├── __init__.py          # Creates and configures the Flask app
│   ├── admin.py             # Admin login, report management, and CSV export
│   ├── db.py                # SQLite connection and database helper functions
│   ├── items.py             # Routes for reports, claims, and the JSON API
│   ├── matcher.py           # Finds possible lost-and-found matches
│   ├── schema.sql           # Creates the items and claims database tables
│   ├── static/
│   │   └── style.css        # Website styles
│   └── templates/           # HTML pages used by Flask
├── data/
│   └── sample_items.csv     # Example reports loaded by setup_db.py --sample
├── tests/
│   └── test_app.py          # Automated tests for the application
├── .env.example             # Example environment settings
├── .gitignore               # Files Git should ignore
├── requirements.txt         # Python packages needed by the project
├── run.py                   # Starts the Flask development server
├── setup_db.py              # Creates, resets, and optionally fills the database
└── README.md                # Project instructions
```

## Screenshots

- How to install

<img width="1106" height="320" alt="command-to-run" src="https://github.com/user-attachments/assets/c21ada06-5979-4fb8-8723-b270f3887e04" />


- Nemo Website

<img width="1656" height="989" alt="Nemo-Website" src="https://github.com/user-attachments/assets/ad00cf63-81ca-4244-9f2f-a1ce6d856bf6" />


## Credits

```
Made by the Nemo team in 2019. Thanks to all the sellers and buyers.
