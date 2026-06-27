# Micro News

A full-stack blog / CMS web application built with Python and Flask. Users can register, write and manage posts, like content, update their profile, and reset their password via email — all running on a clean Bootstrap UI.

> **Portfolio project** — built to demonstrate full-stack Python/Flask skills including authentication, ORM modelling, Blueprint architecture, and form security.

---

## Features

| Area | What it does |
|---|---|
| Authentication | Register, login, logout, session management via Flask-Login |
| Password reset | Secure email token flow (expires in 30 min) using `itsdangerous` |
| Posts | Create, read, update, delete — author-only access enforced (403 otherwise) |
| Likes | Toggle like/unlike on any post; unique per user enforced at DB level |
| Profile | Change username, email, and upload a profile picture (auto-resized to 125×125) |
| Pagination | Home feed and user post pages paginated (6 posts per page) |
| Sidebar | Live clock (vanilla JS) + 5 latest posts injected on every page |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.x |
| Framework | Flask (Application Factory + Blueprints) |
| ORM | Flask-SQLAlchemy |
| Database | SQLite (`site.db`) |
| Auth | Flask-Login + Flask-Bcrypt |
| Forms / CSRF | Flask-WTF + WTForms |
| Email | Flask-Mail (Gmail SMTP) |
| Image processing | Pillow |
| Templating | Jinja2 |
| CSS | Bootstrap 4.3 + custom `main.css` |

---

## Project Structure

```
Micro_News/
├── run.py                  # Entry point — calls create_app()
├── requirements.txt
└── flaskapp/
    ├── __init__.py         # Application factory
    ├── config.py           # Config class (reads from .env)
    ├── models.py           # User, Post, likes (SQLAlchemy models)
    ├── main/               # Blueprint: home (/) and about (/about)
    ├── posts/              # Blueprint: post CRUD + like toggle
    ├── users/              # Blueprint: register, login, account, password reset
    ├── errors/             # Blueprint: 403, 404, 500 handlers
    ├── static/             # main.css, profile_pics/
    └── templates/          # Jinja2 HTML templates
```

---

## Getting Started

### Prerequisites

- Python 3.8+
- A Gmail account with an [App Password](https://support.google.com/accounts/answer/185833) (for password reset emails)

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/shadow492/Micro_News.git
cd Micro_News

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
```

### Environment Variables

Create a `.env` file in the project root:

```
SECRET_KEY=your_long_random_secret_key
EMAIL_USER=your_gmail_address@gmail.com
EMAIL_PASS=your_gmail_app_password
```

> Use a [Gmail App Password](https://support.google.com/accounts/answer/185833) — not your normal account password.

### Initialise the Database

```bash
python -c "from flaskapp import create_app, db; app = create_app(); app.app_context().push(); db.create_all()"
```

### Run

```bash
python run.py
```

Open [http://localhost:5000](http://localhost:5000) in your browser.

---

## Database Schema

```
User ──(one-to-many)──> Post
 │                        │
 └──(many-to-many via likes)──┘
```

- **User** — id, username, email, image_file, password (bcrypt hash)
- **Post** — id, title, content, date_posted, user_id (FK)
- **likes** — composite PK `(user_id, post_id)` — enforces one like per user per post at the DB level

---

## Security Highlights

- Passwords hashed with Bcrypt — never stored in plain text
- CSRF protection on every form via Flask-WTF
- Password reset tokens cryptographically signed and time-limited (`itsdangerous`)
- Author-only edit/delete enforced server-side (HTTP 403 on violation)
- File uploads restricted to `jpg`/`jpeg`/`png`; filenames randomised with `secrets.token_hex`

---

## Dependencies

See [requirements.txt](requirements.txt) for the full list.

Key packages: `Flask`, `Flask-SQLAlchemy`, `Flask-Login`, `Flask-Bcrypt`, `Flask-WTF`, `Flask-Mail`, `Pillow`, `itsdangerous`, `email-validator`.
