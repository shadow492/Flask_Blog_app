# Technical Overview — Micro News

A complete technical reference for the Micro News web application: frameworks, architecture, features, database schema, backend stack, and how all the pieces connect.

---

## Technology Stack

| Layer | Technology | Version / Notes |
|---|---|---|
| Language | Python | 3.x |
| Web Framework | Flask | Micro-framework, WSGI-based |
| ORM | Flask-SQLAlchemy | Wraps SQLAlchemy for Flask |
| Database | SQLite | File-based (`site.db`), swap to PostgreSQL for production |
| Authentication | Flask-Login | Session-based login management |
| Password Hashing | Flask-Bcrypt | Bcrypt adaptive hashing algorithm |
| Forms & CSRF | Flask-WTF + WTForms | Form rendering, validation, and CSRF token injection |
| Email | Flask-Mail | SMTP client, configured for Gmail |
| Image Processing | Pillow | Resizes profile pictures on upload |
| Templating | Jinja2 | Built into Flask, used for all HTML |
| CSS Framework | Bootstrap 4.3 | Loaded from CDN |
| Custom CSS | `main.css` | Card layout, like button, sidebar, navbar overrides |
| JavaScript | Vanilla JS (inline) | Live clock in sidebar only; no JS framework used |

---

## Application Architecture

The app uses the **Application Factory** pattern combined with **Blueprints**.

```
run.py
  └── create_app()                     ← flaskblog/__init__.py
        ├── Flask app instance
        ├── Config (config.py)
        ├── Extensions: db, bcrypt, login_manager, mail
        ├── Blueprint: main       (/, /about)
        ├── Blueprint: posts      (/post/*)
        ├── Blueprint: users      (/register, /login, /account, ...)
        ├── Blueprint: errors     (404, 403, 500 handlers)
        └── Context Processor: inject_sidebar_data → latest_posts
```

### Why the Factory Pattern?
The `Flask(__name__)` object is created inside a function (`create_app()`), not at module level. This means:
- You can call `create_app()` multiple times with different configs (e.g., a test config vs. a production config).
- Extensions are initialised with `ext.init_app(app)` rather than `ext(app)`, which avoids circular imports.

### Why Blueprints?
Blueprints let each feature area (`users`, `posts`, etc.) own its own routes, without a single gigantic `routes.py`. Each blueprint is just a `Blueprint` instance; Flask registers them all on the real app in `create_app()`.

---

## Database

### Engine
SQLite via SQLAlchemy. The database file is `flaskblog/site.db`. For a production deployment this should be replaced with PostgreSQL by changing `SQLALCHEMY_DATABASE_URI` in `config.py`.

### Schema

#### Table: `user`
| Column | Type | Constraints |
|---|---|---|
| `id` | INTEGER | Primary key, auto-increment |
| `username` | VARCHAR(20) | Unique, NOT NULL |
| `email` | VARCHAR(120) | Unique, NOT NULL |
| `image_file` | VARCHAR(20) | NOT NULL, default `default.jpg` |
| `password` | VARCHAR(60) | NOT NULL — stores Bcrypt hash |

#### Table: `post`
| Column | Type | Constraints |
|---|---|---|
| `id` | INTEGER | Primary key, auto-increment |
| `title` | VARCHAR(100) | NOT NULL |
| `date_posted` | DATETIME | NOT NULL, default UTC now |
| `content` | TEXT | NOT NULL |
| `user_id` | INTEGER | Foreign key → `user.id`, NOT NULL |

#### Table: `likes` (Association / Join Table)
| Column | Type | Constraints |
|---|---|---|
| `user_id` | INTEGER | Foreign key → `user.id`, part of composite PK |
| `post_id` | INTEGER | Foreign key → `post.id`, part of composite PK |

The composite primary key on `(user_id, post_id)` enforces the business rule that **a user can only like a post once**. Attempting to insert a duplicate pair raises a database-level constraint error.

### Entity Relationships

```
User ─────────────── Post
 │    (one-to-many)   │
 │    user.posts /    │
 │    post.author     │
 │                    │
 └──── likes ─────────┘
      (many-to-many)
      user.liked_posts /
      post.liked_by
```

- One `User` can have many `Post`s (one-to-many).
- One `User` can like many `Post`s, and one `Post` can be liked by many `User`s (many-to-many via `likes`).

### How to create the tables
```bash
python -c "from flaskblog import create_app, db; app = create_app(); app.app_context().push(); db.create_all()"
```
`db.create_all()` is idempotent — it only creates tables that do not already exist.

---

## Authentication System

### Registration
1. User submits `RegistrationForm`.
2. WTForms validates length, email format, and uniqueness (queries DB).
3. Password is hashed with **Bcrypt** (`bcrypt.generate_password_hash`).
4. A `User` row is inserted; user is redirected to login.

### Login
1. User submits `LoginForm`.
2. Their email is looked up in the DB. If found, `bcrypt.check_password_hash` compares the submitted password against the stored hash.
3. On success, `flask_login.login_user(user, remember=...)` is called — Flask-Login stores the user ID in the session cookie (signed with `SECRET_KEY`).
4. The `?next=` query param is respected so users land where they were trying to go.

### Session Management
Flask-Login handles everything after login:
- `current_user` is available in every route and template.
- `@login_required` decorator redirects unauthenticated users to `/login` and sets `?next=` automatically.
- `login_manager.login_view = 'users.login'` tells Flask-Login where the login page is.

### Password Reset Flow
1. User enters their email on `/reset_password`.
2. `user.get_reset_token()` serialises `{'user_id': id}` with `itsdangerous.URLSafeTimedSerializer`, signed with `SECRET_KEY`. The token expires after **30 minutes**.
3. A reset link containing the token is emailed to the user via Flask-Mail + Gmail SMTP.
4. User clicks the link, hitting `/reset_password/<token>`.
5. `User.verify_reset_token(token)` deserialises and validates the token — returns `None` if expired or tampered.
6. On success, the user sets a new password; it is hashed and saved.

---

## Request Lifecycle (example: viewing the home page)

```
Browser GET /
  → Flask router matches @main.route("/")
  → home() executes:
       context_processor runs → latest_posts injected
       posts = Post.query.order_by(date_posted.desc()).paginate(page=1, per_page=6)
       return render_template('home.html', posts=posts)
  → Jinja2 renders home.html extending layout.html
       layout.html renders navbar, sidebar (latest_posts, JS clock), flash messages
       home.html fills {% block content %} with post cards
  → HTML response sent to browser
  → Bootstrap CSS (CDN) + main.css styles the page
  → Inline JS starts the clock interval
```

---

## Features

### Public Features (no login required)
| Feature | URL | Notes |
|---|---|---|
| Browse all posts | `/` | Paginated, 6 per page, newest first |
| Read a post | `/post/<id>` | Full content, shows like count |
| View a user's posts | `/user/<username>` | Public profile page |
| Register | `/register` | Creates a new account |
| Login | `/login` | Email + password |
| Password reset | `/reset_password` | Email token flow |

### Authenticated Features
| Feature | URL | Notes |
|---|---|---|
| Write a post | `/post/new` | Title + content |
| Edit own post | `/post/<id>/update` | 403 if not the author |
| Delete own post | `/post/<id>/delete` | 403 if not the author |
| Like / unlike a post | `/post/<id>/like` (POST) | Toggles; redirects back to referrer |
| My Posts | `/my_posts` | Own posts with edit/delete, paginated |
| Account settings | `/account` | Change username, email, profile picture |
| Logout | `/logout` | Clears session |

### Sidebar (all pages)
- **Live clock** — Current day, date, and time updated every second via vanilla JS.
- **Latest Posts** — The 5 most recently published posts, injected into every template by a Flask context processor. Requires no changes to individual routes.

---

## Security Notes

| Concern | How it's handled |
|---|---|
| Password storage | Bcrypt hashes — never stored in plain text |
| CSRF attacks | Flask-WTF adds a hidden `{{ form.hidden_tag() }}` CSRF token to every form |
| Session tampering | Session cookie is signed with `SECRET_KEY` using HMAC |
| Password reset forgery | `itsdangerous` token is cryptographically signed and expires in 30 min |
| Authorisation | Route handlers explicitly check `current_user == post.author` and call `abort(403)` |
| File uploads | Only `jpg`, `jpeg`, `png` extensions allowed; filename randomised with `secrets.token_hex` |
| Email credentials | Loaded from environment variables, never hard-coded |

**Production must-dos:**
- Replace `SECRET_KEY = "hello"` with a long random secret (`secrets.token_hex(32)`).
- Replace SQLite with PostgreSQL.
- Run behind a reverse proxy (Nginx) with HTTPS.

---

## Email Configuration

The app sends emails only for password resets. It uses Gmail's SMTP server with TLS.

```
MAIL_SERVER  = smtp.googlemail.com
MAIL_PORT    = 587
MAIL_USE_TLS = True
MAIL_USERNAME = $EMAIL_USER   (set in .env)
MAIL_PASSWORD = $EMAIL_PASS   (set in .env — use a Gmail App Password)
```

Gmail requires an **App Password** (not your normal password) if 2FA is enabled on the account.

---

## Static File Handling

- `main.css` is the single custom stylesheet, served from `flaskblog/static/`.
- Uploaded profile pictures are stored in `flaskblog/static/profile_pics/`.
- Pillow resizes every uploaded image to **125×125 px** before saving, keeping storage and page load sizes small.
- The default profile picture (`default.jpg`) is used for all new accounts.

---

## Dependencies (`requirements.txt`)

| Package | Purpose |
|---|---|
| Flask | Core web framework |
| Flask-SQLAlchemy | SQLAlchemy ORM integration for Flask |
| Flask-Bcrypt | Password hashing |
| Flask-Login | Session-based authentication |
| Flask-Mail | Email sending |
| Flask-WTF | WTForms integration + CSRF |
| WTForms | Form definition and validation |
| Pillow | Image resizing for profile pictures |
| itsdangerous | Signed token generation (password reset) |
| email-validator | WTForms `Email()` validator dependency |
