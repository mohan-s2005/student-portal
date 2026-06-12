# 🎓 Student Portal System

A full-stack student portal web application built with **Python Flask**, **SQLite**, and clean **HTML5/CSS3** utilizing Jinja2 template inheritance.

## 🚀 Key Features Built
- **Secure Password Hashing:** Leverages `werkzeug.security` (PBKDF2 SHA256) to ensure credentials are never stored as plain text.
- **Session Protection:** Prevents unauthorized URL access via structural backend route verification.
- **Dynamic Flash Alerts:** Utilizes Flask's native message flashing engine to handle real-time form validation and authentication feedback.
- **Role-Based Routing:** Differentiates dashboard panels seamlessly based on user access levels.

## 🛠️ Tech Stack Used
- **Backend:** Python 3, Flask
- **Database:** SQLite3
- **Frontend:** Jinja2 Templates, HTML5, Custom CSS

## 💻 How to Run Locally
1. Clone the repository
2. Run `python3 app.py`
3. Open `http://127.0.0.1:5000/` in your browser# student-portal
Student Portal built with Python Flask and SQLite. Includes user registration, login authentication, session handling, and a dashboard. Designed as a learning project for full-stack web development.
