# Folder and File Reference

A file-by-file breakdown of every folder in the project — what each file contains, what its code does, and how it fits into the overall application.

---

## `run.py` — Entry Point

```python
from flaskblog import create_app
app = create_app()
if __name__ == '__main__':
    app.run(debug=True, port=5001)
```

**What it does:** The only file you run directly. It calls the application factory to get a fully configured Flask app, then starts the built-in development web server on port 5001. Nothing else belongs here — all real logic is inside the `flaskblog/` package.

---

## `flaskblog/` — Application Package

### `__init__.py` — Application Factory

**Purpose:** Creates and wires together the entire Flask application.

**What the code does:**
- Instantiates the Flask extensions (`SQLAlchemy`, `Bcrypt`, `LoginManager`, `Mail`) at module level without attaching them to an app yet.
- Defines `create_app()`, which creates the `Flask` instance, loads config from `Config`, then calls `.init_app()` on every extension to bind them to this specific app instance.
- Registers all four Blueprints (`users`, `posts`, `main`, `errors`).
- Registers a **context processor** (`inject_sidebar_data`) that runs before every template render and injects the 5 most recent posts as `latest_posts` — this is what populates the sidebar on every page without any individual route needing to query for it.

**Contribution:** Without this file, nothing exists. It is the root that everything else plugs into.

---

### `config.py` — Configuration

**Purpose:** Centralises all application configuration in one class so it never bleeds into business logic.

| Setting | Value | What it does |
|---|---|---|
| `SECRET_KEY` | `"hello"` | Signs session cookies and CSRF tokens. Should be a long random string in production. |
| `SQLALCHEMY_DATABASE_URI` | `sqlite:///site.db` | Tells SQLAlchemy to use a local SQLite file called `site.db`. |
| `MAIL_SERVER` | `smtp.googlemail.com` | Gmail SMTP server for sending password-reset emails. |
| `MAIL_PORT` | `587` | Standard TLS port for Gmail. |
| `MAIL_USE_TLS` | `True` | Encrypts the SMTP connection. |
| `MAIL_USERNAME` | env var `EMAIL_USER` | Gmail address — loaded from environment, never hard-coded. |
| `MAIL_PASSWORD` | env var `EMAIL_PASS` | Gmail app password — loaded from environment, never hard-coded. |

**Contribution:** Keeps secrets out of source code and makes it trivial to swap out configuration (e.g., a production config class could inherit from this and override the database URI and secret key).

---

### `models.py` — Database Models

**Purpose:** Defines the shape of every table in the database using SQLAlchemy's ORM (Object-Relational Mapper).

#### `likes` (Association Table)
```python
likes = db.Table('likes',
    db.Column('user_id', db.ForeignKey('user.id'), primary_key=True),
    db.Column('post_id', db.ForeignKey('post.id'), primary_key=True)
)
```
A pure join table with no model class. Stores which user has liked which post. The composite primary key ensures a user can only like a post once.

#### `User` Model
| Column | Type | Notes |
|---|---|---|
| `id` | Integer | Primary key |
| `username` | String(20) | Unique, required |
| `email` | String(120) | Unique, required |
| `image_file` | String(20) | Filename of profile picture, defaults to `default.jpg` |
| `password` | String(60) | Bcrypt hash |
| `posts` | Relationship | One-to-many back-reference to all posts written by this user |
| `liked_posts` | Relationship | Many-to-many back-reference via the `likes` table (added by `Post.liked_by`) |

Also contains:
- `get_reset_token()` — serialises the user's ID into a signed, time-limited token for password reset emails.
- `verify_reset_token(token)` — deserialises and validates the token; returns `None` if expired or tampered.

#### `Post` Model
| Column | Type | Notes |
|---|---|---|
| `id` | Integer | Primary key |
| `title` | String(100) | Required |
| `date_posted` | DateTime | Defaults to UTC now |
| `content` | Text | Required, unlimited length |
| `user_id` | Integer (FK) | Foreign key to `user.id` |
| `liked_by` | Relationship | Many-to-many to `User` via `likes` table, `lazy='dynamic'` |

Also contains:
- `like_count()` — returns the integer count of users who liked this post.
- `is_liked_by(user)` — returns `True` if the given user has liked this post (used in templates to toggle the like button style).

**Contribution:** Every piece of data the app reads or writes goes through these classes. SQLAlchemy translates Python operations into SQL automatically.

---

## `flaskblog/main/` — Main Blueprint

### `__init__.py`
Empty. Required to make Python treat this directory as a package.

### `routes.py`

**Routes defined:**

| Route | Function | What it does |
|---|---|---|
| `/` and `/home` | `home()` | Queries all posts ordered by newest first, paginates to 6 per page, renders `home.html`. The `page` number comes from the URL query string (`?page=2`). |
| `/about` | `about()` | Simply renders the static `about.html` page. |

**Contribution:** Serves the two non-authenticated public pages of the site.

---

## `flaskblog/posts/` — Posts Blueprint

### `__init__.py`
Empty. Package marker.

### `forms.py`

Defines `PostForm` (used for both creating and updating posts):
- `title` — required text field, max 100 chars.
- `content` — required textarea.
- `submit` — submit button.

Uses Flask-WTF which automatically adds CSRF protection to the form.

### `routes.py`

**Routes defined:**

| Route | Method | Auth required | Function | What it does |
|---|---|---|---|---|
| `/post/new` | GET, POST | Yes | `new_post()` | Shows blank form on GET; on POST validates, creates a `Post` object linked to `current_user`, saves to DB, redirects home. |
| `/post/<id>` | GET | No | `post()` | Fetches post by ID (404 if not found), renders full post detail page. |
| `/post/<id>/update` | GET, POST | Yes | `update_post()` | Only accessible by the post's author (403 otherwise). Populates the form with existing data on GET; updates `title` and `content` on POST and commits. |
| `/post/<id>/delete` | POST | Yes | `delete_post()` | Only accessible by the author (403 otherwise). Deletes the post from DB, redirects home with a flash message. |
| `/post/<id>/like` | POST | Yes | `like_post()` | Toggles the current user's like on a post. If already liked, removes it; if not liked, adds it. Redirects back to the referring page using `request.referrer`. |

**Contribution:** All content creation and interaction in the app flows through this blueprint.

---

## `flaskblog/users/` — Users Blueprint

### `__init__.py`
Empty. Package marker.

### `forms.py`

Defines five forms:

| Form | Fields | Purpose |
|---|---|---|
| `RegistrationForm` | username, email, password, confirm_password | New account creation. Has custom validators that query the DB to check for duplicate username/email. |
| `LoginForm` | email, password, remember | Authenticates a user. |
| `UpdateAccountForm` | username, email, picture | Updates profile info. Custom validators only check for duplicates if the value actually changed (so submitting the same username doesn't error). |
| `RequestResetForm` | email | First step of password reset — verifies the email exists. |
| `ResetPasswordForm` | password, confirm_password | Second step — sets the new password after token validation. |

### `utils.py`

Two standalone helper functions:

**`save_picture(form_picture)`**
- Generates a random 8-byte hex filename to avoid collisions.
- Preserves the original file extension.
- Opens the image with Pillow, resizes it to 125×125px (to keep page loads fast), saves it to `static/profile_pics/`.
- Returns the new filename so it can be stored in the database.

**`send_reset_email(user)`**
- Generates a signed reset token via `user.get_reset_token()`.
- Builds a `flask_mail.Message` with the reset link (using `_external=True` to get an absolute URL that works in emails).
- Sends the email via the configured Gmail SMTP server.

### `routes.py`

**Routes defined:**

| Route | Method | Auth | Function | What it does |
|---|---|---|---|---|
| `/register` | GET, POST | Redirect if logged in | `register()` | Validates form, hashes password with Bcrypt, creates `User`, saves to DB, redirects to login. |
| `/login` | GET, POST | Redirect if logged in | `login()` | Validates form, checks password hash, calls `login_user()`. Respects the `?next=` query param to send the user to where they were trying to go. |
| `/logout` | GET | — | `logout()` | Calls `logout_user()`, redirects home. |
| `/account` | GET, POST | Yes | `account()` | Shows and processes the account update form. Saves picture if uploaded, updates username/email, commits. |
| `/user/<username>` | GET | No | `user_posts()` | Shows all posts by a specific user (public profile). |
| `/my_posts` | GET | Yes | `my_posts()` | Shows only the current user's own posts with Edit and Delete actions. |
| `/reset_password` | GET, POST | Redirect if logged in | `reset_request()` | Validates email exists, calls `send_reset_email()`, flashes instructions. |
| `/reset_password/<token>` | GET, POST | Redirect if logged in | `reset_token()` | Validates token age/signature, shows new password form, updates hash on submit. |

**Contribution:** Handles the complete user identity lifecycle — registration, authentication, profile management, and account recovery.

---

## `flaskblog/errors/` — Errors Blueprint

### `__init__.py`
Empty. Package marker.

### `handlers.py`

Registers three **app-wide** error handlers using `@errors.app_errorhandler()` (not `.errorhandler()` which would be blueprint-scoped only):

| Handler | HTTP Status | Template |
|---|---|---|
| `error_404` | 404 Not Found | `errors/404.html` |
| `error_403` | 403 Forbidden | `errors/403.html` |
| `error_500` | 500 Internal Server Error | `errors/500.html` |

Each returns the rendered template along with the correct numeric status code (important — Flask defaults to 200 if you omit it).

**Contribution:** Ensures users see a styled, on-brand error page instead of a raw browser error when something goes wrong.

---

## `flaskblog/templates/` — HTML Templates

All templates extend `layout.html` using Jinja2's template inheritance system.

| Template | Extends | Purpose |
|---|---|---|
| `layout.html` | — | Master layout: navbar, sidebar (clock + latest posts), Bootstrap JS/CSS includes, flash messages block, `{% block content %}` slot |
| `home.html` | layout | Lists all posts as cards with author, date, excerpt, like button, pagination |
| `post.html` | layout | Full post detail view with like button and edit/delete controls for the author |
| `create_post.html` | layout | Shared form page for both creating and updating posts (the `legend` variable changes the heading) |
| `account.html` | layout | Profile picture display and account update form |
| `my_posts.html` | layout | Current user's own posts with Edit and Delete buttons, empty-state message |
| `user_posts.html` | layout | Public view of any user's posts (no edit/delete controls) |
| `about.html` | layout | Static about page |
| `login.html` | layout | Login form |
| `register.html` | layout | Registration form |
| `reset_request.html` | layout | Password reset — email entry step |
| `reset_token.html` | layout | Password reset — new password step |
| `errors/403.html` | layout | Forbidden error page |
| `errors/404.html` | layout | Not found error page |
| `errors/500.html` | layout | Server error page |

---

## `flaskblog/static/` — Static Assets

| File/Folder | Purpose |
|---|---|
| `main.css` | All custom styles for the site — navbar, post cards, like button, sidebar, typography, pagination |
| `profile_pics/` | Uploaded and resized user profile pictures. `default.jpg` is the fallback for new accounts. |
