### Description

Nemo is an application where we can report lost and found items.It is for students or staff in a college.


#### FEATURES

- without account we can view or report lost and found items
- Possible matches: item pages automatically show matching items and let others send a message with their contact info if they found or own the item
- Admin can delete reports 
- automatically hides reports older than 30 days
- after reporting generates a unique 8-character code to view messages and mark the item as returned.
- the report's contact info is only visible to admin and never shown on the site
## SETUP STEPS

Requirements:  Python 3 required.

1. Install Python 3 
2. Create `python -m venv .venv` and activate `.venv\Scripts\activate` a virtual environment inside the project folder 
3. Install dependencies using 'pip install -r requirements.txt'
4. Create the environment file by copying 'copy .env.example' to '.env'
5. Initialize the database using 'python setup_db.py'
6. Start the server with 'python run.py' and open http://127.0.0.1:5050 in a browser.


### Settings
copy .env.example to .env to set up the app's basic configuration

| Name | Meaning | Default |
|---|---|---|
| SECRET_KEY |  a secret password used by the app to keep data safe | change-me-to-a-random-string |
| ADMIN_PIN | the PIN needed to open the admin page| change-this-pin |
| PORT |  the port number used to run the website locally|5050|
| HIDE_AFTER_DAYS | number of days after which old reports are automatically hidden|30|




## Folder structure



```
nemo/
  run.py                  starts the Flask web server
  setup_db.py             creates the SQLite database and loads sample items
  requirements.txt        lists the Python packages needed to run the app
  .env.example            template for the environment settings (.env)
  app/                    main application code
    items.py              handles reporting, searching, messaging, and returning items
    matcher.py            finds possible matches between lost and found reports
    admin.py              handles admin login, viewing contacts, deleting posts, and CSV export
    db.py                 connects the app to the SQLite database
    schema.sql            SQL commands used to create the database tables
    templates/            HTML pages for the website
    static/               CSS styling for the website
  data/sample_items.csv   sample lost and found items for testing
  tests/                  automatically checks that the app's features work properly.
```



## Screenshots

### home Page
![Home page](screenshots/home-page.png)

### report an Item
![Report an item](screenshots/report-item.png)

### Report confirmation & secret Code
![Report confirmation](screenshots/report-success.png)

### Item details & possible matches
![Item details](screenshots/possible-match.png)

### Manage messages
![Manage messages](screenshots/item-messages.png)

### Marked as returned
![Item returned](screenshots/item-messages-return.png)

### Admin panel
![Admin panel](screenshots/admin-panel.png)


