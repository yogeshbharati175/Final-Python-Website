# TaskFlow – Python Flask Task Management Website

**Swynex Internship – Task 4: Final Python Application**

TaskFlow is a responsive task-management website using Python Flask, SQLite and HTML/CSS. It supports user accounts and personal task management.

## Features
- User registration and login with hashed passwords.
- Personal dashboard for each user.
- Add, view, edit, complete and delete tasks.
- SQLite database with Flask-SQLAlchemy.
- Form validation and friendly error messages.
- Login-protected routes and user-specific task access.
- Responsive interface.

## Technology
Python 3.9+, Flask, Flask-SQLAlchemy, Flask-Login, SQLite, HTML, CSS and JavaScript.

## Structure
```text
Final_Python_Website/
├── app.py
├── config.py
├── requirements.txt
├── README.md
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   └── error.html
└── static/
    └── css/style.css
```

## Run on Windows / VS Code
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```
Open **http://127.0.0.1:5000**, register an account and manage your tasks. SQLite database is created automatically.

## Validation and error handling
- Username requires at least 3 characters.
- Password requires at least 8 characters.
- Email and task title are required.
- Task title is limited to 120 characters; description to 500.
- Users can only update or delete their own tasks.
- Invalid task IDs return a 404 page.

## Production notes
Set a strong `SECRET_KEY` environment variable before deployment. Do not use Flask debug mode in production; deploy behind a production WSGI server with HTTPS.

## GitHub upload
Create an empty GitHub repository, then run:
```bash
git init
git add .
git commit -m "Build Flask TaskFlow website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/Final-Python-Website.git
git push -u origin main
```
Replace `YOUR-USERNAME` with your GitHub username. If origin already exists, use `git remote set-url origin YOUR-REPOSITORY-URL`.

## Author
Add your name here.
