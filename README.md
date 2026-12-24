# Nemo

Nemo is a web application used for lost and found on campus. It can be used by college students, visitors, faculty members, teaching and non-teaching staff, and the college management.

People can use it to report items they have lost or found on campus. This helps people find their lost items and also helps those who have found something get in touch with its owner.

## Features

### 1. View lost and found items

On the homepage, we can see the recently reported lost and found items along with their names, places and dates.

We can click on an item to view its complete description and other details. The homepage also displays the total number of items returned so far.

### 2. Search and filter items

There is a search bar and two filters on the homepage that help us find an item.

- **Search** – We can search for an item using its name, description or place.
- **Type** – We can choose between Lost, Found, or Lost and found.
- **Category** – We can choose from the following categories.
  - All
  - Electronics
  - ID and cards
  - Keys
  - Books and notes
  - Bags
  - Clothing
  - Other

We can use the search bar and filters together or individually. After selecting the required options, click on **Filter** to view the results.

### 3. Report a lost or found item

To report an item, click on either **I lost something** or **I found something** at the top of the page.

Fill in the following details.

- Item name
- Category
- Place where the item was lost or found
- Date
- Description of the item
- Phone number or email address

The date cannot be in the future. Once all the details are filled in, click on **Report item**.

The phone number or email address entered while reporting an item is visible to the admin and is not displayed publicly.

### 4. Secret code

After successfully reporting an item, we get a secret code.

This code is displayed only once, so make sure to save it along with the link to the reported item.

The secret code is required to:

- Read messages received about the reported item.
- Mark the item as returned.

The secret code is not required to claim an item or send a message.

### 5. Possible matches

Nemo suggests possible matches between lost and found items.

For example, if someone reports a lost calculator and another person reports a found calculator, Nemo may suggest them as possible matches.

It compares items of opposite types belonging to the same category. It checks for common words in their names and descriptions and gives an additional point if the places match.

Up to three possible matches are displayed on the item details page.

### 6. Claim an item or send a message

If we find an item that belongs to us or come across a report of an item we have found, we can send a message to the person who reported it.

Open the item and enter the following details.

- Your name
- Your phone number or email address
- A message

Click on **Send message**.

The person who reported the item can now read the message using their secret code and contact us using the details provided.

### 7. Manage a reported item

To manage an item you have reported:

1. Open the reported item.
2. Scroll down to **Did you report this?**
3. Enter the secret code received while reporting the item.
4. Click on **Open messages**.

Here, you can view the messages received along with the sender's name, contact details and the date the message was sent.

Once the item has been returned to its owner, click on **Mark as returned**.

The item will no longer appear on the homepage, and the number of returned items will be updated.

### 8. Admin page

The admin page can be accessed by clicking on **Admin** at the bottom of the website and entering the admin PIN.

The admin can:

- View all lost and found reports, including older and returned items.
- View the contact details of the person who reported an item.
- Check the number of messages received for each item.
- Check whether an item has been returned.
- Delete an item along with its messages.
- Download the item details as a CSV file.
- Log out of the admin page.

### 9. Automatically hide older reports

By default, items reported more than 30 days ago are hidden from the homepage and possible match suggestions.

These items are still stored in the database and can be viewed by the admin. They can also be accessed using their direct links.

The number of days can be changed in the `.env` file.

## Setup and Installation

Follow the steps below to run Nemo on your laptop.

### Step 1: Install Python

Download and install Python from the official website.

[Download Python](https://www.python.org/downloads/)

Python 3.12 or 3.14 is recommended for this setup.

If you are using Windows, make sure to select **Add Python to PATH** if the option is available during installation.

Once the installation is complete, open Command Prompt or Terminal and check whether Python is installed.

**Windows**

```bash
py --version
```

**macOS**

```bash
python3 --version
```

**Ubuntu 24.04**

You can install Python and the required tools using the following commands.

```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv
python3 --version
```

If Python is installed successfully, its version will be displayed in the terminal.

### Step 2: Download the project

1. Open the Nemo repository on GitHub.
2. Click on the green **Code** button.
3. Click on **Download ZIP**.
4. Extract the downloaded ZIP file.
5. Open the extracted folder containing `run.py`, `setup_db.py` and `requirements.txt`.

You can also clone the repository if you already have Git installed.

### Step 3: Open the project in VS Code

You can download VS Code from the link below if you do not have it installed.

[Download Visual Studio Code](https://code.visualstudio.com/)

1. Open VS Code.
2. Click on **File > Open Folder**.
3. Select the Nemo project folder.
4. Click on **Terminal > New Terminal**.

Make sure the terminal is opened in the folder containing `run.py` and `requirements.txt`.

If you are using Windows, select **Command Prompt** from the terminal dropdown in VS Code for the commands given below.

You can also use Command Prompt or Terminal directly without installing VS Code.

### Step 4: Create a virtual environment

A virtual environment helps keep the packages required by Nemo separate from other Python projects on your laptop.

Run the following command to create a virtual environment.

**Windows**

```bash
py -m venv .venv
```

**macOS/Linux**

```bash
python3 -m venv .venv
```

### Step 5: Activate the virtual environment

**Windows (Command Prompt)**

```bash
.venv\Scripts\activate.bat
```

**macOS/Linux**

```bash
source .venv/bin/activate
```

Once activated, you should usually see `(.venv)` at the beginning of your terminal prompt.

### Step 6: Install the dependencies

Run the following command to install the packages required by Nemo.

```bash
python -m pip install -r requirements.txt
```

This installs the following dependencies.

- **Flask** – Used to build and run the web application.
- **python-dotenv** – Used to load settings from the `.env` file.

Nemo uses SQLite as its database. SQLite is included with standard Python installations, so there is no need to install a separate database server.

### Step 7: Set up the .env file

The project contains a file named `.env.example`.

Create a copy of this file and name it `.env`. You can do this manually or use the following command.

**Windows (Command Prompt)**

```bash
copy .env.example .env
```

**macOS/Linux**

```bash
cp .env.example .env
```

If you already have a `.env` file, you can skip the copying step.

Open the `.env` file. It contains four settings.

```env
SECRET_KEY=your_secret_key_here
ADMIN_PIN=0000
PORT=5050
HIDE_AFTER_DAYS=30
```

To generate your own secret key, run the following command in the terminal.

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Copy the generated key and replace `your_secret_key_here` with it.

Change the value of `ADMIN_PIN` to a PIN of your choice. You can leave the remaining settings unchanged.

Save the file before proceeding.

**Note:** Do not upload your `.env` file to GitHub as it contains your secret key and admin PIN.

### Step 8: Set up the database

Before running Nemo for the first time, we need to create the database.

There are two ways to set up the database. Choose any one of them.

**Option 1: Create a database with sample items**

```bash
python setup_db.py --sample
```

This creates a database named `nemo.db` and adds 11 sample lost and found items from `data/sample_items.csv`.

It also displays the secret code for the last sample item added.

With the default settings, only 10 sample items will appear on the homepage because one of the items was reported 45 days ago.

This option is useful if you want to try out the application and its features.

**Option 2: Create an empty database**

```bash
python setup_db.py
```

This creates an empty database where you can start reporting your own items.

If `nemo.db` already exists, you can skip this step and continue to the next step.

### Step 9: Run the application

Run the following command in the terminal.

```bash
python run.py
```

Once the application starts, open your browser and go to:

[http://127.0.0.1:5050](http://127.0.0.1:5050)

You should now be able to see the Nemo homepage.

To access the admin page, click on **Admin** at the bottom of the homepage or visit:

[http://127.0.0.1:5050/admin/](http://127.0.0.1:5050/admin/)

Enter the admin PIN that you set in the `.env` file.

Keep the terminal open while using the application.

To stop the application, press `Ctrl + C` in the terminal.

### Running Nemo again

The next time you want to run Nemo, open the project folder and activate the virtual environment.

**Windows (Command Prompt)**

```bash
.venv\Scripts\activate.bat
python run.py
```

**macOS/Linux**

```bash
source .venv/bin/activate
python run.py
```

You do not need to install the dependencies or create the database again.

### Resetting the database (Optional)

If you want to delete the existing database and start again with sample items, run:

```bash
python setup_db.py --reset --sample
```

To start again with an empty database, run:

```bash
python setup_db.py --reset
```

**Warning:** Resetting the database will permanently delete all existing reports and messages. Stop the application before resetting the database.

## Settings

The settings of the application can be changed in the `.env` file.

| Setting | Example value | Description |
|---|---|---|
| `SECRET_KEY` | Generated secret key | Used by Flask to sign session data and maintain the admin login session. It is required to run the application. |
| `ADMIN_PIN` | `0000` | The PIN required to log in to the admin page. Change it to a PIN of your choice. |
| `PORT` | `5050` | The port on which the application runs. |
| `HIDE_AFTER_DAYS` | `30` | The number of days after which older reports are hidden from the homepage, possible match suggestions and the public API. |

For example, if you change `PORT` from `5050` to `5000`, you can access the application at `http://127.0.0.1:5000`.

Similarly, if you change `HIDE_AFTER_DAYS` from `30` to `60`, reports older than 60 days will be hidden.

Make sure to save the `.env` file and restart the application after making any changes.

## Project Structure

```text
nemo/
├── app/
│   ├── static/
│   │   └── style.css
│   ├── templates/
│   │   ├── _card.html
│   │   ├── admin_login.html
│   │   ├── admin.html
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
├── data/
│   └── sample_items.csv
├── screenshots/
│   ├── admin.png
│   ├── homepage.png
│   └── report.png
├── tests/
│   └── test_app.py
├── .env
├── .env.example
├── .gitignore
├── LICENSE
├── nemo.db
├── README.md
├── requirements.txt
├── run.py
└── setup_db.py
```

### Main files and folders

| File or Folder | Purpose |
|---|---|
| `app/` | Contains the main application code. |
| `app/static/` | Contains the CSS file used to style the website. |
| `app/templates/` | Contains the HTML files used to display the different pages of the application. |
| `app/__init__.py` | Creates the Flask application and sets up its configuration. |
| `app/admin.py` | Handles admin login, logout, viewing reports, deleting items and downloading CSV files. |
| `app/db.py` | Handles database connections and adding new items to the database. |
| `app/items.py` | Handles reporting, searching, filtering, viewing items, sending messages and marking items as returned. |
| `app/matcher.py` | Finds possible matches between lost and found items. |
| `app/schema.sql` | Defines the structure of the items and claims tables in the database. |
| `data/sample_items.csv` | Contains sample lost and found items used while setting up the database. |
| `screenshots/` | Contains screenshots of the application. |
| `tests/test_app.py` | Contains tests to check whether the main features of the application work correctly. |
| `.env` | Stores the local settings of the application. |
| `.env.example` | Contains example settings used to create the `.env` file. |
| `.gitignore` | Specifies the files and folders that Git should ignore. |
| `LICENSE` | Contains the MIT License for the project. |
| `nemo.db` | SQLite database that stores the reported items and messages. |
| `README.md` | Contains information about the project and instructions to set it up. |
| `requirements.txt` | Lists the Python packages required to run Nemo. |
| `run.py` | Starts the application. |
| `setup_db.py` | Creates the database and optionally adds sample items. |

The `.env` and `nemo.db` files are created during the setup process.

## Running the Tests

Nemo includes tests to check whether the main features of the application are working correctly.

To run the tests, activate the virtual environment and run the following command from the project folder.

```bash
python -m unittest discover -s tests
```

The tests check the following features.

- Reporting an item, sending a message and marking it as returned.
- Rejecting invalid reports.
- Hiding older reports.
- Finding possible matches.
- Keeping private information out of the public API.
- Admin login, CSV export and deletion of items.

The tests use a temporary database, so they do not affect the existing reports in `nemo.db`.

## Screenshots

The following screenshots show Nemo running on my laptop.

### Homepage

The homepage displays the lost and found items along with the search bar, filters and the number of items returned so far.

![Nemo Homepage](screenshots/homepage.png)

### Report an Item

This page allows users to report an item they have lost or found on campus.

![Report an Item](screenshots/report.png)

### Admin Page

The admin page displays all the reported items, contact details, message counts and return status. It also provides options to delete items and download the item details as a CSV file.

![Admin Page](screenshots/admin.png)

## License

This project is licensed under the [MIT License](LICENSE).

Copyright (c) 2026 Sahyadri Open Source Community (SOSC)