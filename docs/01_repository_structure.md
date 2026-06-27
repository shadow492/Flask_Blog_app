# Repository Structure

This document explains the top-level layout of the Micro News repository and what each entry is responsible for.

---

## Top-Level Layout

```
flask-blog/
├── flaskblog/              # Main application package (all source code lives here)
│   ├── __init__.py         # App factory — creates and configures the Flask app
│   ├── config.py           # Configuration class (secret key, DB URI, mail settings)
│   ├── models.py           # SQLAlchemy database models (User, Post, likes table)
│   ├── site.db             # SQLite database file (auto-generated, not committed)
│   ├── .env                # Environment variables (email credentials etc.) — never commit
│   │
│   ├── main/               # Blueprint: home page and about page
│   ├── posts/              # Blueprint: create, read, update, delete, and like posts
│   ├── users/              # Blueprint: register, login, logout, account, password reset
│   ├── errors/             # Blueprint: custom HTTP error pages (403, 404, 500)
│   │
│   ├── templates/          # All Jinja2 HTML templates
│   └── static/             # Static assets (CSS, profile pictures)
│
├── instance/               # Flask instance folder (may hold instance-specific config)
├── docs/                   # Project documentation (this folder)
├── run.py                  # Entry point — runs the Flask development server
├── requirements.txt        # Python package dependencies
└── README.md               # Project overview
```

---

## Key Concepts Behind the Structure

### Application Factory (`__init__.py`)
Flask is initialised using the **application factory pattern** (`create_app()`). This means the app object is not created at import time — it is built inside a function. This makes the app easier to test and configure for different environments.

### Blueprints
Instead of putting every route in one file, the project is split into **Blueprints** — each blueprint is a self-contained mini-application for one area of functionality (`main`, `posts`, `users`, `errors`). They are registered on the app inside `create_app()`.

### Templates and Static Files
All HTML lives in `flaskblog/templates/`. All CSS and uploaded images live in `flaskblog/static/`. Flask resolves both paths automatically.

### Database File
`site.db` is the SQLite database file. It is created automatically by `db.create_all()` and lives inside the `flaskblog/` package directory. It should **not** be committed to version control in a real project.

### Entry Point
`run.py` is the only file you ever execute directly (`python run.py`). It calls `create_app()` and starts the development server.
