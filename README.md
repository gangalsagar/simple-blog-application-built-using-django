# 📝 Django Minimal Blog

A simple, clean blog application built with **Django** following the **MVT (Model-View-Template)** architecture. Supports listing all blog posts and viewing individual post details, with data dynamically fetched from a SQLite database.

---

## 🚀 Features

- 📋 List all blog posts on the home page
- 🔍 View individual post detail pages
- 📅 Posts ordered by newest first
- 🛠️ Django Admin panel for managing posts (add, edit, delete)
- 💾 SQLite database (zero setup required)

---

## 🏗️ Project Structure

```
blog/
├── blog/                   # Project config (settings, root URLs)
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── posts/                  # Blog app
│   ├── migrations/         # Database migrations
│   ├── templates/
│   │   └── posts/
│   │       ├── base.html
│   │       ├── post_list.html
│   │       └── post_detail.html
│   ├── admin.py
│   ├── models.py           # Post model
│   ├── views.py            # post_list, post_detail views
│   └── urls.py             # App-level URL routing
├── db.sqlite3              # SQLite database
└── manage.py
```

---

## ⚙️ Tech Stack

| Layer      | Technology              |
|------------|-------------------------|
| Backend    | Python 3, Django        |
| Database   | SQLite (built-in)       |
| Templating | Django Template Language|
| Admin      | Django Admin (built-in) |

---

## 🛠️ Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/django-minimal-blog.git
cd django-minimal-blog
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

- **Windows:** `venv\Scripts\activate`
- **Mac/Linux:** `source venv/bin/activate`

### 3. Install dependencies

```bash
pip install django
```

### 4. Apply migrations

```bash
python manage.py migrate
```

### 5. Create a superuser (for Admin access)

```bash
python manage.py createsuperuser
```
Follow the prompts to set a username and password.

### 6. Run the development server

```bash
python manage.py runserver
```

---

## 🌐 URLs

| URL                          | Description              |
|------------------------------|--------------------------|
| `http://127.0.0.1:8000/`     | Home — All blog posts    |
| `http://127.0.0.1:8000/1/`   | Detail view of post #1   |
| `http://127.0.0.1:8000/admin/` | Django Admin panel     |

---

## 🗄️ Data Model

```python
class Post(models.Model):
    title      = models.CharField(max_length=200)
    content    = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
```

Posts are ordered by **newest first** (`-created_at`).

---

## ✍️ Adding Blog Posts

Log in to the Django admin panel at `http://127.0.0.1:8000/admin/` using your superuser credentials, then navigate to **Posts → Add Post**.

---

## 📄 License

This project is open-source and free to use under the [MIT License](LICENSE).
