# Nemo Lost and Found Mangagement Systems
## DESCRIPTION
Nemo is a platform where students or faculty of a particular college/workplace environment can find their missing items or report if they find a new one.
## FEATURES
1.Users can search their missing items in the already existing panel or write a report stating their phone number, email and missing items.
2.If they have found something, there is a separate panel regarding the same.
3.There are filters for specific items.
4.There is a security PIN where admin can login.
## SETUP
1. Download or clone the Nemo repository.
2. Open the project folder in VS Code.
3. Create a virtual environment:
   python -m venv venv
4. Activate the virtual environment:
   Windows:
   venv\Scripts\activate
5. Install the dependencies:
   python -m pip install -r requirements.txt
6. Create the environment configuration file:
   Copy-Item .env.example .env
7. Initialize the database with sample data:
   python setup_db.py --sample
8. Start the application:
   python run.py
9. Open http://127.0.0.1:5050 in your browser.
## SETTINGS
SECRET_KEY-Used by Flask for application security and session signing
ADMIN_PIN-PIN used for administrator access.Set your own PIN
PORT-Port on which the application run(5050)
HIDE_AFTER_DAYS-Controls the number of days used for the application's item-hiding setting(30)

## PROJECT STRUCTURE
Original Repository has these main files:
- app/ – Contains the main Flask application and its supporting modules.
- data/ – Contains sample item data.
- tests/ – Contains application tests.
- .env.example – Template for application settings.
- requirements.txt – Lists the Python packages needed.
- run.py – Starts the Flask application.
- setup_db.py – Creates and initializes the database.
- README.md – Project documentation

## SCREENSHOTS
### Nemo Homepage
![Nemo Homepage](screenshots/homepage.png.png)

### Found Items
![Found Items](screenshots/found-items.png)
### Lost Items
![Lost Items](screenshots/lostreport.png.png)

### Features
![Feature1](screenshots/feature1.png.png)
![Feature2](screenshots/feature2.png.png)
![Feature3](screenshots/feature3.png.png)
![Feature4](screenshots/feature4.png.png)
![Feature5](screenshots/feature5.png.png)
