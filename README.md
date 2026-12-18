# WTM Library Management System (`library_ms`)

A modular, Django-based Library Management System developed as part of the **Women Techmakers (WTM) Bambili × Gwarinpa Mentorship Program 2026**.

This project demonstrates core backend web development concepts using the **MVT (Model-View-Template)** architecture, including environment isolation and dependency management with `uv`, modular Django app architecture, custom URL routing, session-based authentication, CRUD workflows with `ModelForm` validation, server-side pagination, `django-import-export` admin integration, a `BookRequest` borrowing workflow, and Git version control.

---

## 🛠️ Tech Stack & Environment

- **Language:** Python 3.12+
- **Framework:** Django 5.x (MVT Architecture, Django ORM)
- **Third-Party Packages:** `django-import-export`
- **Database:** SQLite (default development database)
- **Frontend / Templates:** Django Template Language (DTL), HTML5, CSS3
- **Environment & Dependency Manager:** [`uv`](https://github.com/astral-sh/uv) (`pyproject.toml`, `uv.lock`, `requirements_dev.txt`)
- **Version Control:** Git & GitHub

---

## ✨ Key Features

- **Modular Multi-App Architecture:** Clean separation of concerns across `accounts`, `author_app`, `book_app`, `genre_app`, and `home`.
- **User Authentication & Profiles:** Session-based registration, login, logout, and user profile management (`accounts`).
- **Author Management:** Create, view (paginated), update, and delete authors (`author_app`).
- **Genre Management:** Create, categorize, view (paginated), update, and delete genres (`genre_app`).
- **Book Catalog:** Full CRUD with `ModelForm` validation, Many-to-Many genre tagging, and availability status tracking (`book_app`).
- **Book Borrowing Workflow:** `BookRequest` system linking users to books with request and return date tracking (`book_app`).
- **Server-Side Pagination:** Paginated listing views for efficient catalog browsing.
- **Bulk Data Import / Export:** Django Admin integration using `django-import-export`.
- **Template Inheritance:** Shared navigation bar and base layout (`templates/base/base.html` and `templates/base/navbar.html`) with DTL.

---

## 🗄️ Database Design & Documentation

System design documents and the database schema diagram are included inside the repository:

- **Design Document:** [`docs/Design.pdf`](docs/Design.pdf)
- **Database Schema Diagram:**

![Library Management System Design Schema](docs/images/Library%20Management%20System%20Design%20Schema.png)

---

## 🔗 Pages & URLs

> Replace or adjust any path below if your `urls.py` uses a different prefix or parameter name.

| Page / Feature | App | URL Path | Template | Access |
| :--- | :--- | :--- | :--- | :--- |
| **Home / Dashboard** | `home` | `/` | `templates/base/index.html` | Public |
| **Register** | `accounts` | `/accounts/register-page/` | `templates/auth/registration.html` | Public |
| **Login** | `accounts` | `/accounts/login-page/` | `templates/auth/login.html` | Public |
| **Logout** | `accounts` | `/accounts/logout/` | — *(redirect)* | Authenticated |
| **User Profile** | `accounts` | `/accounts/profile/` | `templates/auth/profile.html` | Authenticated |
| **Display Authors** | `author_app` | `/author/display/` | `templates/author/display_author.html` | Authenticated |
| **Create Author** | `author_app` | `/author/create-author/` | `templates/author/create_author.html` | Authenticated |
| **Update Author** | `author_app` | `/author/update-author/<id>/` | `templates/author/update_author.html` | Authenticated |
| **Delete Author** | `author_app` | `/author/delete-author/<id>/` | — *(redirect)* | Authenticated |
| **Display / Create Genres** | `genre_app` | `/genre/display/` | `templates/genre/display_genre.html` | Authenticated |
| **Update Genre** | `genre_app` | `/genre/update/<id>/` | `templates/genre/update_genre.html` | Authenticated |
| **Delete Genre** | `genre_app` | `/genre/delete/<id>/` | — *(redirect)* | Authenticated |
| **Display / Create Books** | `book_app` | `/book/display-books/` | `templates/book/display_books.html` | Authenticated |
| **Update Book** | `book_app` | `/book/update-book/<id>/` | `templates/book/update_books.html` | Authenticated |
| **Delete Book** | `book_app` | `/book/delete-book/<id>/` | — *(redirect)* | Authenticated |
| **Book Request** | `book_app` | `/book/make-a-book-request/` | `templates/book_request/bookrequest.html` | Authenticated |
| **Django Admin** | `admin` | `/admin/` | Built-in Admin UI | Superuser |

---

## 📂 Project Directory Structure

```text
WTM_Library_Management_System_milasha/
├── accounts/                        # User authentication, registration, login, and profile module
│   ├── migrations/
│   │   ├── __init__.py
│   │   └── 0001_initial.py
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── author_app/                      # Author domain module (CRUD)
│   ├── migrations/
│   │   ├── __init__.py
│   │   └── 0001_initial.py
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── book_app/                        # Book catalog & BookRequest borrowing module
│   ├── migrations/
│   │   ├── __init__.py
│   │   ├── 0001_initial.py
│   │   ├── 0002_rename_books_book.py
│   │   └── 0003_book_status_bookrequest.py
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── docs/                            # Design documentation & schema diagrams
│   ├── images/
│   │   └── Library Management System Design Schema.png
│   └── Design.pdf
├── genre_app/                       # Genre domain module (CRUD & categories)
│   ├── migrations/
│   │   ├── __init__.py
│   │   ├── 0001_initial.py
│   │   ├── 0002_alter_genre_category.py
│   │   └── 0003_alter_genre_category.py
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── home/                            # Landing/home page module
│   ├── migrations/
│   │   └── __init__.py
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── library_ms/                      # Core Django project configuration
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py                  # App registration & template DIRS setup
│   ├── urls.py                      # Root URL dispatcher
│   └── wsgi.py
├── src/
│   └── wtm_library_ms_milasha/
│       └── __init__.py
├── templates/                       # Global Templates Folder
│   ├── auth/
│   │   ├── login.html
│   │   ├── profile.html
│   │   └── registration.html
│   ├── author/
│   │   ├── create_author.html
│   │   ├── display_author.html
│   │   └── update_author.html
│   ├── base/
│   │   ├── base.html                # Master layout shell
│   │   ├── index.html               # Home page template
│   │   └── navbar.html              # Global navigation bar
│   ├── book/
│   │   ├── display_books.html
│   │   └── update_books.html
│   ├── book_request/
│   │   └── bookrequest.html
│   ├── genre/
│   │   ├── display_genre.html
│   │   └── update_genre.html
│   └── author.html
├── .gitignore
├── .python-version
├── manage.py
├── pyproject.toml                   # uv configuration
├── README.md
├── requirements_dev.txt             # Frozen dependencies
└── uv.lock                          # Locked dependency versions