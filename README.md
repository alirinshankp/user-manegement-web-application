# User Management Web App — Task 1

## Project Flow
1. User opens the app in browser → sees a form and user table
2. User fills name + email → submits form
3. Flask receives POST request → inserts data into SQLite
4. Page reloads → table shows updated list of users

## Technologies Used
- **Backend:** Python 3, Flask
- **Frontend:** HTML, CSS
- **Database:** SQLite (built into Python, no installation needed)

## Folder Structure
```
python-fullstack-task1/
├── app.py
├── database.db          ← auto-created on first run
├── templates/
│   └── index.html
├── static/
│   └── style.css
└── README.md
```

## How to Run

### 1. Install Flask
```bash
pip install flask
```

### 2. Run the app
```bash
python app.py
```

### 3. Open browser
```
http://127.0.0.1:5000/
```

> **Note:** `database.db` is created automatically on first run. No manual setup needed!
# user-manegement-web-application
# user-manegement-web-application
# user-manegement-web-application
