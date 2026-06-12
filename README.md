# ShareURL / Uploadly

A universal upload & share tool built with **Django** and **Python**. Upload text snippets, images, and videos — get an instant shareable link with a QR code. Includes HTML/CSS/JS project hosting, privacy controls, a full admin panel, analytics, and SEO-optimised landing pages.

---

## Table of Contents

1. [Features](#features)
2. [Tech Stack](#tech-stack)
3. [Project Structure](#project-structure)
4. [Local Development Setup](#local-development-setup)
   - [Prerequisites](#prerequisites)
   - [Step 1 — Clone the Repository](#step-1--clone-the-repository)
   - [Step 2 — Create a Virtual Environment](#step-2--create-a-virtual-environment)
   - [Step 3 — Install Dependencies](#step-3--install-dependencies)
   - [Step 4 — Configure Environment Variables](#step-4--configure-environment-variables)
   - [Step 5 — Run Database Migrations](#step-5--run-database-migrations)
   - [Step 6 — Set Admin Credentials](#step-6--set-admin-credentials)
   - [Step 7 — Start the Development Server](#step-7--start-the-development-server)
5. [All Available URLs](#all-available-urls)
6. [Admin Panel Guide](#admin-panel-guide)
7. [Upload via curl](#upload-via-curl)
8. [API Reference](#api-reference)
9. [Environment Variables](#environment-variables)
10. [Database](#database)
11. [File & Upload Limits](#file--upload-limits)
12. [PWA & SEO](#pwa--seo)
13. [Production Deployment](#production-deployment)
14. [Troubleshooting](#troubleshooting)

---

## Features

- **Drag & Drop Upload** — drop any file directly onto the home page
- **Ctrl+V Paste** — paste images from clipboard without clicking anything
- **curl Upload** — upload from your terminal in one command
- **Markdown Rendering** — text uploads are rendered as styled HTML if they contain Markdown
- **Reading Time Badge** — estimated read time shown on text uploads
- **Privacy Controls**
  - Password-protect any upload
  - Set an expiry date and time
  - Auto-delete after N views
  - One-time secret links
- **QR Code Generation** — every upload automatically gets a scannable QR code
- **HTML/CSS/JS Project Hosting** — host full static front-end projects at `/p/<slug>/`
- **Full Admin Panel** — dashboard, uploads, messages, projects, analytics, settings
- **Message Archiving** — inbox with read/archive/bulk-delete + auto-archive by age
- **Analytics** — upload trends, view counts, file type breakdown
- **SEO / AEO / GEO Landing Pages** — purpose-built pages for search traffic
- **PWA Support** — installable as a Progressive Web App, works offline
- **Keyboard Shortcuts** — `Ctrl+Enter` to upload, `Esc` to dismiss modals
- **Social Share Buttons** — share to Twitter/X, WhatsApp, Telegram, email

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.11 |
| Framework | Django 5.x |
| Database | SQLite (zero-config, file-based) |
| Static Files | WhiteNoise (served directly from Django) |
| Sessions | Django file-based sessions |
| Image Processing | Pillow |
| URL Slugs | python-slugify |
| Frontend | Vanilla HTML / CSS / JavaScript |
| Fonts | JetBrains Mono, system-ui |

No Node.js, no npm, no build step required.

---

## Project Structure

```
uploadly/                     Django project config
├── settings.py               All configuration (DB, static, media, sessions)
├── urls.py                   Root URL dispatcher
└── wsgi.py                   WSGI entry point

core/                         Main application
├── models.py                 Upload, HostedProject, ContactMessage models
├── views.py                  All public and admin views
├── urls.py                   All URL patterns
└── migrations/               Database schema migrations
    ├── 0001_initial.py
    └── 0002_contactmessage_archive.py

templates/                    All HTML templates
├── base.html                 Public base layout
├── home.html                 Upload home page
├── view.html                 View/share an upload
├── host.html                 HTML/CSS/JS project hosting
├── project_view.html         Hosted project live preview
├── about.html                About page
├── contact.html              Contact form
├── privacy.html              Privacy policy
├── terms.html                Terms of service
├── offline.html              PWA offline fallback
├── seo/                      SEO landing page templates
└── admin/                    Admin panel templates
    ├── base.html             Admin layout (sidebar, nav)
    ├── login.html
    ├── dashboard.html
    ├── uploads.html
    ├── messages.html         Inbox + archived tabs
    ├── projects.html
    ├── analytics.html
    └── settings.html

static/
├── css/main.css              All styles (dot-grid bg, shimmer button, etc.)
├── js/main.js                All frontend logic (drag-drop, paste, XHR, etc.)
├── icons/                    PWA icons
└── manifest.json             PWA web app manifest

media/                        Uploaded files — auto-created on first upload
sessions/                     Session files — auto-created on first login
uploads/                      Legacy upload directory
db.sqlite3                    SQLite database — auto-created after migrate
manage.py                     Django management CLI
pyproject.toml                Python dependencies
```

---

## Local Development Setup

### Prerequisites

| Tool | Version | How to Check |
|---|---|---|
| Python | **3.11 or higher** | `python3 --version` |
| pip | 21+ | `pip --version` |
| Git | any | `git --version` |

> **Windows users:** replace `python3` with `python` in every command below. If you have multiple Python versions, use `py -3.11` to be explicit.

---

### Step 1 — Clone the Repository

```bash
git clone https://github.com/your-username/uploadly.git
cd uploadly
```

---

### Step 2 — Create a Virtual Environment

A virtual environment keeps this project's packages separate from your system Python.

**macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows — Command Prompt:**
```cmd
python -m venv venv
venv\Scripts\activate.bat
```

**Windows — PowerShell:**
```powershell
python -m venv venv
venv\Scripts\Activate.ps1
```

Once activated you will see `(venv)` at the start of your terminal prompt. You must keep this active for every command in the steps below.

---

### Step 3 — Install Dependencies

```bash
pip install django pillow python-slugify whitenoise
```

What each package does:

| Package | Purpose |
|---|---|
| `django` | Web framework — views, ORM, templates, sessions, CSRF |
| `pillow` | Image processing for uploaded images |
| `python-slugify` | Generates clean URL slugs for hosted projects |
| `whitenoise` | Serves static files without a separate web server |

To verify everything installed correctly:

```bash
python3 -c "import django, PIL, slugify, whitenoise; print('All OK')"
```

---

### Step 4 — Configure Environment Variables

The app runs with sensible defaults out of the box. For a proper local setup, create a `.env` file in the project root (same folder as `manage.py`):

```bash
# macOS / Linux
touch .env

# Windows
type nul > .env
```

Add this content to `.env`:

```env
SECRET_KEY=replace-this-with-a-long-random-string
DEBUG=True
ADMIN_USERNAME=admin
ADMIN_PASSWORD=changeme
```

**Generate a strong SECRET_KEY:**

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(50))"
```

Copy the output and paste it as `SECRET_KEY`.

To have Django load this file automatically, install `python-dotenv`:

```bash
pip install python-dotenv
```

Then open `uploadly/settings.py` and add these two lines at the very top:

```python
from dotenv import load_dotenv
load_dotenv()
```

> If you skip the `.env` file, the app still works — it uses a built-in insecure default key. That is fine for local testing only.

---

### Step 5 — Run Database Migrations

This creates `db.sqlite3` with all required tables:

```bash
python3 manage.py migrate
```

You should see output like:

```
Operations to perform:
  Apply all migrations: contenttypes, core, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying core.0001_initial... OK
  Applying core.0002_contactmessage_archive... OK
  Applying sessions.0001_initial... OK
```

---

### Step 6 — Set Admin Credentials

Open `uploadly/settings.py` and find or add these two lines:

```python
ADMIN_USERNAME = 'admin'
ADMIN_PASSWORD = 'your-secure-password'
```

Or set them as environment variables in your `.env` file (preferred):

```env
ADMIN_USERNAME=admin
ADMIN_PASSWORD=your-secure-password
```

These are the credentials you will use to log into `/admin/login/`.

> There is no `createsuperuser` command — the admin system is custom-built and uses these settings directly.

---

### Step 7 — Start the Development Server

```bash
python3 manage.py runserver 0.0.0.0:5000
```

The app is now running. Open your browser:

```
http://localhost:5000
```

To stop the server at any time press `Ctrl+C`.

---

## All Available URLs

### Public Pages

| Page | URL |
|---|---|
| Home / Upload | `http://localhost:5000/` |
| View an upload | `http://localhost:5000/v/<upload-id>/` |
| Project hosting | `http://localhost:5000/host/` |
| View hosted project | `http://localhost:5000/p/<slug>/` |
| About | `http://localhost:5000/about/` |
| Contact | `http://localhost:5000/contact/` |
| Privacy Policy | `http://localhost:5000/privacy/` |
| Terms of Service | `http://localhost:5000/terms/` |

### SEO Landing Pages

| Page | URL |
|---|---|
| Image to URL | `http://localhost:5000/image-to-url/` |
| Video to URL | `http://localhost:5000/video-to-url/` |
| PDF to URL | `http://localhost:5000/pdf-to-url/` |
| Text to URL | `http://localhost:5000/text-to-url/` |
| Secure File Sharing | `http://localhost:5000/secure-file-sharing/` |
| One-Time Link | `http://localhost:5000/one-time-link/` |
| Free Static Hosting | `http://localhost:5000/free-static-hosting/` |
| Host HTML/CSS/JS | `http://localhost:5000/host-html-css-js/` |

### Admin Panel

| Page | URL |
|---|---|
| Admin Login | `http://localhost:5000/admin/login/` |
| Dashboard | `http://localhost:5000/admin/dashboard/` |
| Uploads | `http://localhost:5000/admin/uploads/` |
| Messages | `http://localhost:5000/admin/messages/` |
| Projects | `http://localhost:5000/admin/projects/` |
| Analytics | `http://localhost:5000/admin/analytics/` |
| Settings | `http://localhost:5000/admin/settings/` |

### Technical / PWA

| File | URL |
|---|---|
| XML Sitemap | `http://localhost:5000/sitemap.xml` |
| Robots.txt | `http://localhost:5000/robots.txt` |
| Service Worker | `http://localhost:5000/service-worker.js` |

---

## Admin Panel Guide

1. Navigate to `http://localhost:5000/admin/login/`
2. Enter your `ADMIN_USERNAME` and `ADMIN_PASSWORD`
3. You are taken to the dashboard

| Section | What you can do |
|---|---|
| Dashboard | See total uploads, messages, storage used, and recent activity at a glance |
| Uploads | Browse all uploads, filter by type, delete individual uploads |
| Messages | Read contact form submissions; mark as read, archive, or delete |
| Projects | View and delete hosted HTML/CSS/JS projects |
| Analytics | Charts showing upload trends, view counts, and file type breakdown |
| Settings | Update site-wide settings |

### Message Auto-Archive

On the **Messages** page, enter a number of days in the Auto-Archive field and click **Run Auto-Archive**. Every read message older than that many days is automatically moved to the **Archived** tab. You can restore or permanently delete archived messages at any time.

---

## Upload via curl

You can upload without opening a browser at all.

**Upload a text snippet:**
```bash
curl -X POST http://localhost:5000/api/upload/ \
  -F "type=text" \
  -F "content=Hello, world!"
```

**Upload an image:**
```bash
curl -X POST http://localhost:5000/api/upload/ \
  -F "type=image" \
  -F "file=@/path/to/photo.png"
```

**Upload a video:**
```bash
curl -X POST http://localhost:5000/api/upload/ \
  -F "type=video" \
  -F "file=@/path/to/clip.mp4"
```

**Upload with a password:**
```bash
curl -X POST http://localhost:5000/api/upload/ \
  -F "type=text" \
  -F "content=Secret note" \
  -F "password=mysecretpass"
```

**Upload with expiry (ISO 8601 format):**
```bash
curl -X POST http://localhost:5000/api/upload/ \
  -F "type=text" \
  -F "content=This disappears soon" \
  -F "expires_at=2025-12-31T23:59:00Z"
```

**Upload that deletes itself after 3 views:**
```bash
curl -X POST http://localhost:5000/api/upload/ \
  -F "type=text" \
  -F "content=Only 3 people can see this" \
  -F "delete_after_views=3"
```

All responses return JSON:

```json
{
  "id": "aB3xK9mZ",
  "url": "/v/aB3xK9mZ/",
  "type": "text"
}
```

---

## API Reference

### `POST /api/upload/`

Create a new upload.

| Field | Type | Required | Description |
|---|---|---|---|
| `type` | string | Yes | `text`, `image`, or `video` |
| `content` | string | For text | The text content |
| `file` | file | For image/video | The file to upload |
| `password` | string | No | Password to protect the upload |
| `expires_at` | string | No | ISO 8601 datetime — upload expires at this time |
| `delete_after_views` | integer | No | Auto-delete after this many views |

### `POST /api/projects/`

Create a hosted HTML/CSS/JS project.

```json
{
  "project_name": "My Landing Page",
  "html_content": "<h1>Hello</h1>",
  "css_content": "h1 { color: hotpink; }",
  "js_content": "console.log('ready')",
  "type": "permanent"
}
```

| Field | Values | Description |
|---|---|---|
| `type` | `permanent` / `temporary` | Temporary projects expire after a set date |
| `expiration_date` | ISO 8601 string | Required if `type` is `temporary` |

### `GET /api/projects/<slug>/`

Fetch project metadata as JSON.

### `GET /api/projects/<slug>/raw/`

Fetch the raw HTML source of a hosted project.

### Admin APIs (require active admin session)

| Method | URL | Action |
|---|---|---|
| `DELETE` | `/api/admin/uploads/<id>/delete/` | Delete an upload |
| `POST` | `/api/admin/messages/<id>/read/` | Mark message as read |
| `POST` | `/api/admin/messages/<id>/archive/` | Archive a message |
| `POST` | `/api/admin/messages/<id>/unarchive/` | Restore from archive |
| `POST` | `/api/admin/messages/<id>/delete/` | Delete a message |
| `POST` | `/api/admin/messages/bulk-archive/` | Archive multiple messages |
| `POST` | `/api/admin/messages/bulk-delete-archived/` | Delete all archived |
| `DELETE` | `/api/admin/projects/<id>/delete/` | Delete a hosted project |
| `POST` | `/api/admin/settings/` | Update site settings |
| `POST` | `/api/contact/` | Submit contact form |

---

## Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `SECRET_KEY` | Recommended | insecure fallback | Django cryptographic secret — always change in production |
| `DEBUG` | No | `True` | Set to `False` in production to hide error details |
| `ADMIN_USERNAME` | Yes | — | Username for the admin panel |
| `ADMIN_PASSWORD` | Yes | — | Password for the admin panel |

---

## Database

The project uses **SQLite** by default. No database server setup is needed — the database is a single file (`db.sqlite3`) that is created automatically when you run migrations.

### Models

| Model | DB Table | Description |
|---|---|---|
| `Upload` | `uploads` | Text/image/video uploads with privacy settings |
| `HostedProject` | `hosted_projects` | HTML/CSS/JS projects hosted at `/p/<slug>/` |
| `ContactMessage` | `contact_messages` | Messages from the contact form |

### Upload fields

| Field | Type | Notes |
|---|---|---|
| `id` | 8-char random string | Primary key, used in share URL |
| `type` | text / image / video | |
| `content` | text | Text content or file path |
| `is_private` | boolean | |
| `password` | string | Hashed before storage |
| `delete_after_views` | integer | Null = no limit |
| `expires_at` | datetime | Null = never |
| `views` | integer | Incremented on each visit |

### Switching to PostgreSQL (optional)

```bash
pip install psycopg2-binary
```

Replace the `DATABASES` block in `uploadly/settings.py`:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'uploadly',
        'USER': 'your_user',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

Then re-run migrations:

```bash
python3 manage.py migrate
```

---

## File & Upload Limits

| Setting | Value | Where to change |
|---|---|---|
| Max upload size | **100 MB** | `DATA_UPLOAD_MAX_MEMORY_SIZE` in `settings.py` |
| Max file size | **100 MB** | `FILE_UPLOAD_MAX_MEMORY_SIZE` in `settings.py` |
| Supported images | PNG, JPG, JPEG, GIF, WEBP | Validated in `views.py` |
| Supported videos | MP4, WEBM, MOV, AVI | Validated in `views.py` |
| Text | Any plain text or Markdown | No size limit beyond the global max |

Uploaded files are stored in the `media/` directory at the project root. Back this folder up if you want to keep uploads across reinstalls.

---

## PWA & SEO

The app is a fully installable Progressive Web App:

- **Manifest:** `/static/manifest.json`
- **Service Worker:** `/service-worker.js` (registered automatically)
- **Offline Page:** shown when the user is offline

To install on mobile: open the site in Chrome or Safari and tap **Add to Home Screen**.

XML sitemap and robots.txt are auto-generated at `/sitemap.xml` and `/robots.txt`.

---

## Production Deployment

### With Gunicorn + Nginx (recommended)

**1. Install Gunicorn:**
```bash
pip install gunicorn
```

**2. Set production environment variables:**
```bash
export SECRET_KEY="your-production-secret-key"
export DEBUG=False
export ADMIN_USERNAME="admin"
export ADMIN_PASSWORD="your-very-strong-password"
```

**3. Collect static files:**
```bash
python3 manage.py collectstatic --noinput
```

**4. Start Gunicorn:**
```bash
gunicorn uploadly.wsgi:application --bind 0.0.0.0:5000 --workers 3
```

**5. Example Nginx config** (save to `/etc/nginx/sites-available/uploadly`):

```nginx
server {
    listen 80;
    server_name yourdomain.com;

    client_max_body_size 110M;

    location /static/ {
        alias /path/to/uploadly/staticfiles/;
    }

    location /media/ {
        alias /path/to/uploadly/media/;
    }

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Production checklist

- [ ] `DEBUG=False`
- [ ] Strong random `SECRET_KEY`
- [ ] `ALLOWED_HOSTS` set to your domain in `settings.py`
- [ ] `collectstatic` run
- [ ] Nginx or Caddy in front of Gunicorn
- [ ] HTTPS via Let's Encrypt / Certbot
- [ ] Strong `ADMIN_USERNAME` and `ADMIN_PASSWORD`
- [ ] Regular backup of `db.sqlite3` and `media/`

---

## Troubleshooting

### `ModuleNotFoundError: No module named 'django'`

Your virtual environment is not active. Run:

```bash
# macOS / Linux
source venv/bin/activate

# Windows CMD
venv\Scripts\activate.bat
```

### `OperationalError: no such table: uploads`

Migrations have not been applied. Run:

```bash
python3 manage.py migrate
```

### CSS / JavaScript not loading (404s)

In development, make sure `DEBUG = True` in `settings.py`. Django only serves static files automatically when DEBUG is True.

For production, run:

```bash
python3 manage.py collectstatic --noinput
```

### Admin login not working

- Confirm `ADMIN_USERNAME` and `ADMIN_PASSWORD` match what you set in `settings.py` or `.env`
- Clear browser cookies and try again
- Make sure the `sessions/` folder exists:
  ```bash
  mkdir -p sessions
  ```

### Uploaded files not displaying

The `media/` folder must exist and be writable:

```bash
mkdir -p media
```

Also confirm `MEDIA_URL = '/media/'` and `MEDIA_ROOT = BASE_DIR / 'media'` are present in `settings.py` (they are by default).

### `TemplateSyntaxError: block tag 'title' appears more than once`

Pull the latest code — this was a known bug that has been fixed. The mobile header in `templates/admin/base.html` now uses `{% block page_title %}` instead of `{% block title %}`.

### Port 5000 already in use

Run on a different port:

```bash
python3 manage.py runserver 0.0.0.0:8080
```

Then open `http://localhost:8080` in your browser.

### `sessions/` folder missing error

```bash
mkdir -p sessions
```

The file-based session engine needs this directory to exist.

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and test locally
4. Commit: `git commit -m 'Add my feature'`
5. Push and open a Pull Request

---

## License

MIT License — free to use, modify, and distribute for personal or commercial projects.
