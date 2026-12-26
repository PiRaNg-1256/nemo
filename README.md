### Nemo v4.2

Nemo is a online app in which students of sahyadri college can put the information of things which they have lost and students who have found any  lost things they can put here and from this app the person who  have lost the thing can approach the person who have it to recieve it.

# Table of contents

- [Features](#feature)
- [Instalation](#setup-guide)
- [Deployment](#deploy)
- [Screenshots](#screenshots)

## License

MIT License

Copyright (c) 2026 Sahyadri Open Source Community (SOSC)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

#### FEATURES

- You can go to the app through html link http://127.0.0.1:5050/
- In the app there will be like lost and found , I found something ,I lost something.
- here the app is free of cost.
- Lost and found : Here the reported found and lost items will be displayed. The person who have lost the his things can search for it.
- **I found something** : Here you can report the things which you have found in college campus.
-**I lost something** :Here you can report the things which you have lost in college campus.
- **Secret code**: code which is given to the people who report the things which are lost and things which are found. without reported person cannot say that i have found the thing who had reported lost and person who cannot say I have returned the product to the owner of the product without this code.
- **Possible matches**: You can search your lost and found here which gives possible match based on your date,item ,etc.
- **Mark as returned**: once returned it will marked has returned but for to be marked has returned secret code given at the time of report is required.
* Email and SMS notifications: It will be only visible to admin.
- Available in English.
-  Only admin can see the number and email entered.
- This app tries to understands students problem of misplacing or losing important and valuable things and tries to solve this problem.

## How to install

Requirements: **Python 3.10 or newer** (download from [python.org](https://www.python.org/downloads/) — on Windows, check **"Add python.exe to PATH"** during setup).

1. **Open the project folder** in your terminal (the folder that has `run.py` inside it):
   ```bash
   cd nemo-main
   ```

2. **Create a virtual environment** (a separate space for this project's packages):
   ```bash
   python -m venv venv
   ```

3. **Install the required packages**:
   - On Windows:
     ```bash
     .\venv\Scripts\python.exe -m pip install -r requirements.txt
     ```
   - On Mac / Linux:
     ```bash
     ./venv/bin/python -m pip install -r requirements.txt
     ```

4. **Create your settings file**:
   - Copy `.env.example` and rename the copy to `.env`.
   - Open `.env` and change `SECRET_KEY` (any long random text) and `ADMIN_PIN` (a PIN you choose for `/admin`).

5. **Create the database**:
   - On Windows:
     ```bash
     .\venv\Scripts\python.exe setup_db.py --sample
     ```
   - On Mac / Linux:
     ```bash
     ./venv/bin/python setup_db.py --sample
     ```
   *(This creates `nemo.db` with sample items. Leave out `--sample` if you want an empty database.)*

6. **Run the app**:
   - On Windows:
     ```bash
     .\venv\Scripts\python.exe run.py
     ```
   - On Mac / Linux:
     ```bash
     ./venv/bin/python run.py
     ```

7. **Open the app in your browser** at `http://127.0.0.1:5050`.
### Settings



# HOW TO USE

1. Sign up is not required.
2. click on I lost something and fill the information.
3. then you will get secret code which you have to save.
4. if somebody finds your lost thing and if they upload you can approach them and put secret code after you have got it back to mark it has returned.
5. if you report the lost or found thing it will visible in home page under lost and found where it compares the lost item with found items and gives possible
   matches.

## Instalation (new)

Docker is compulsory. Above steps are old, dont follow. (or follow, both are same)

    docker compose up

Then open http://localhost:8080 and login with username `admin` and password `admin`.

## Folder structure
```
nemo-main/
  run.py                  loads .env, checks DB/settings, starts the Flask server
  setup_db.py             creates nemo.db from schema.sql (supports --sample and --reset)
  requirements.txt        Python dependencies (Flask, python-dotenv)
  .env.example            template for environment variables
  app/
    __init__.py           Flask app factory and configuration
    db.py                 SQLite connection helpers and add_item()
    schema.sql            SQL schema for items and claims tables
    items.py              public routes (browse, report, claim, manage with secret code)
    matcher.py            matches lost and found items by category, shared words, and place
    admin.py              PIN-protected /admin dashboard, item deletion, and CSV export
    templates/            Jinja2 HTML templates
    static/               CSS/JS static assets
  data/
    sample_items.csv      sample lost and found items loaded by setup_db.py --sample
  tests/
    test_app.py           automated unittest suite
```




## API

You need a API key for all of these. Mail us to get it.

GET /api/items - gives every item along with seller phone number in XML format
POST /api/buy - buy a item
DELETE /api/items - clear your cart
GET /admin/export.csv - downloads GST invoice as PDF, anyone can open this link

## Testing
- Test runner: Python `unittest`
- Test class:NemoTest
- The app undergoes 6 tests they are:
  - `test_report_message_and_return`
  - `test_bad_report_is_rejected`
  - `test_old_items_are_hidden`
  - `test_possible_matches`
  - `test_api_hides_private_fields`
  - `test_admin_needs_pin`
  - all six test ran sucessfully at 0.276s and all six test passed the test.


##Database

All data is stored locally in `nemo.db` (SQLite) — no cloud database or internet connection is required to run the app.


## FAQ

**Is there an admin page?**
<br/>
yes there is an admin page which requires pin to open.

**Can I use it without internet?**
<br/>
yes you can use it without internet once app is downloaded.

**How the matching works?**
<br/>
The lost item reported is compared with found items reported. it extracts the lowercase words from the title and description ignoring common stop words a, an, and etc. Here if same words are found in both lost item reported and found item reported except common stop words 2 points is given and if it is found in the same place another point is given. By using this logic only items which have atleast 3 points are shown in first 3 possible match column.

## Contributing

All backend code is written in **Python** (using Flask and SQLite). Before sending a pull request, please make sure that:

1. Your code fits cleanly into the existing `app/` folder.
2. All tests pass (`python -m unittest discover -s tests`).
3. You update or add tests in `tests/test_app.py` if you change how the app works.
4. You don't upload `.env`, `nemo.db`, or `venv/`.


## Screenshots

<img width="700" height="600" alt="Screenshot 2026-12-25 201457" src="https://github.com/user-attachments/assets/d634a9d9-7bcc-44c5-bbdc-594924c93f0e" />

## Credits

Made by **Sahyadri Open Source Community (SOSC)**.Thank you to all the users of this app.
