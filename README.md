
# Nemo – Campus Lost and Found

Nemo is a web-based campus lost-and-found application that helps students report and locate misplaced belongings. Students can post details about lost or found items, browse existing reports, and send messages to the people who reported them through the claim feature.
The application also includes a simple matching system to help users identify reports that may be related to their missing belongings.

## Table of Contents

- [Features](#features)
- [Tools Used](#tools-used)
- [Installation and Setup](#installation-and-setup)
- [How to Use](#how-to-use)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [API](#api)
- [Screenshots](#screenshots)
- [License](#license)

## Features

- **Report Lost or Found Items:** Submit reports with details such as item name, category, location, date, description, and contact information.
- **Browse Reports:** View lost and found item reports on the homepage.
- **Search and Filter:** Find reports using available search and filter options.
- **Possible Matches:** Identify potentially related reports using matching words and locations.
- **Claim Messages:** Contact the person who posted an item through the available claim feature.
- **Report Management:** Use a unique secret code to view claims and manage a report, including marking an item as returned.
- **Admin Panel:** View and delete reports, check claim counts, and export report data as a CSV file.
- **Automatic Report Visibility:** Older reports can be hidden based on the configured number of days.

## Tools Used

| Tool | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| SQLite | Database |
| HTML | Page structure |
| CSS | Styling |
| python-dotenv | Environment variable management |

## Installation and Setup

Follow these steps to run Nemo locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Obsidian8921/nemo.git
cd nemo
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

If PowerShell blocks script execution, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate the environment again.

**macOS / Linux:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file by copying the example file:

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

**macOS / Linux:**

```bash
cp .env.example .env
```

Open the `.env` file and enter the required configuration values.

### 5. Set Up the Database

To initialise the database with sample data, run:

```bash
python setup_db.py --sample
```

To initialise it without sample data, run:

```bash
python setup_db.py
```

### 6. Run the Application

```bash
python run.py
```

Open the following address in your browser:

```text
http://127.0.0.1:5050
```

## How to Use

### Reporting an Item

1. Open the application homepage.
2. Choose whether you want to report a lost or found item.
3. Enter the required item details.
4. Submit the report.

### Finding an Item

1. Browse the reports displayed on the homepage.
2. Use the available search and filter options.
3. Check the possible matches displayed for relevant reports.

### Claiming an Item

1. Open the report for the item you are interested in.
2. Use the claim option to contact the person who posted it.
3. Provide the required information.

### Managing a Report

1. Open the report management page.
2. Enter the secret code associated with your report.
3. View claims and update the report status when required.

### Admin Panel

The admin panel allows authorised users to manage reports and access available administrative options. Access it using the configured admin PIN.

## Configuration

Nemo uses environment variables stored in the `.env` file.

| Variable | Description | Default |
|---|---|---|
| `SECRET_KEY` | Secret key used by the application | Required |
| `ADMIN_PIN` | PIN used to access the admin panel | Required |
| `PORT` | Port on which the application runs | `5050` |
| `HIDE_AFTER_DAYS` | Number of days after which older reports are hidden | `30` |

Example:

```env
SECRET_KEY=your-long-random-secret-key
ADMIN_PIN=your-private-admin-pin
PORT=5050
HIDE_AFTER_DAYS=30
```

**Note:** Do not upload your `.env` file to GitHub. It may contain private configuration values. Use `.env.example` to show the required variables without sharing actual secrets.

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
│   ├── static/
│   │   └── style.css
│   │
│   └── templates/
│       ├── base.html
│       ├── index.html
│       ├── _card.html
│       ├── report.html
│       ├── reported.html
│       ├── item.html
│       ├── manage.html
│       ├── admin.html
│       └── admin_login.html
│
├── data/
│   └── sample_items.csv
│
├── tests/
│
├── screenshots/
│
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
├── requirements.txt
├── run.py
└── setup_db.py
```

## API

Nemo provides an API endpoint for retrieving item reports.

### GET `/api/items`

Returns the available item reports.

**Optional query parameters:**

| Parameter | Description |
|---|---|
| `kind` | Filter reports by item type, such as lost or found |
| `category` | Filter reports by category |
| `q` | Search reports using a query |

**Example:**

```text
http://127.0.0.1:5050/api/items?kind=lost
```

## Screenshots

The following screenshots demonstrate the main sections and features of Nemo.

### 1. Homepage

<p align="center">
  <img width="1035" height="880" alt="image" src="https://github.com/user-attachments/assets/0057fc21-7c17-453d-ac7a-88ce0757e98e" />
  <img width="1077" height="891" alt="image" src="https://github.com/user-attachments/assets/e76f2bf2-8753-4c8f-9aed-f9f8a54a1303" />
</p>

### 2. Reporting an Item

<p align="center">
  <img width="1071" height="892" alt="image" src="https://github.com/user-attachments/assets/9399cd94-df7d-41ef-89ce-b8cafad3295d" />
  <img width="937" height="897" alt="image" src="https://github.com/user-attachments/assets/761bbc72-6ab7-4852-aee9-6d8a73a3370c" />
</p>

### 3. Item Details and Possible Matches

<p align="center">
  <img width="1075" height="892" alt="image" src="https://github.com/user-attachments/assets/32209951-2f40-4cfb-89cd-6651220146ac" />
  <img width="1090" height="897" alt="image" src="https://github.com/user-attachments/assets/97499b0c-f262-4652-8b64-0c58ed578ba3" />
</p>

### 4. Admin Panel

<p align="center">
  <img width="1066" height="416" alt="image" src="https://github.com/user-attachments/assets/0b6afa5a-872f-407d-90cf-f8cb8812e5cc" />
  <img width="1058" height="892" alt="image" src="https://github.com/user-attachments/assets/fda249f7-1ef5-4977-9698-0ca7f5e4eff9" />
  <img width="1102" height="887" alt="image" src="https://github.com/user-attachments/assets/5be494fa-6445-40b6-a9df-567afee58384" />
</p>

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for more information.
