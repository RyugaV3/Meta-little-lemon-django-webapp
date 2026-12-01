# Little Lemon — Django Web Application

A graded coursework project from the **Django Web Framework** course developed by **Meta Platforms, Inc.** and delivered through Coursera as part of the **Meta Full-Stack Developer Professional Certificate**.

The project demonstrates the practical application of Django by extending a restaurant web application originally provided by Meta.

## Website Preview

### Homepage

![Homepage](./screenshots/homepage.png)

### About

![About](./screenshots/about.png)

### Restaurant Menu

![Menu](./screenshots/menu.png)

### Dynamic Menu Item Pages

| Bruschetta | Greek Salad |
|---|---|
| ![Bruschetta](./screenshots/bruschetta.png) | ![Greek Salad](./screenshots/greek-salad.png) |

### Booking

![Booking](./screenshots/booking.png)

## Project Overview

Little Lemon is a fictional neighbourhood restaurant transitioning from a static website to a database-driven web application using the Django framework.

Building upon the existing application, starter code, templates and visual assets provided by Meta Platforms, Inc., the primary objective of this assignment was to develop the restaurant's Menu and Menu Item pages, enabling dynamic content retrieval and display through a relational database.

| Project Details | |
|---|---|
| Course Provider | [Meta Platforms, Inc.](https://about.meta.com/) |
| Learning Platform | [Coursera](https://www.coursera.org/) |
| Programme | Meta Full-Stack Developer Professional Certificate |
| Course | [Django Web Framework](https://www.coursera.org/learn/django-web-framework) |
| Assessment | Graded Peer-Reviewed Assignment |
| Project Type | Database-Driven Web Application |
| Technologies | Python, Django, HTML, CSS |
| Database | SQLite |
| Architecture | Model-View-Template (MVT) |
| Development Environment | Python 3.13.5, Django 6.0.6 |
| Version Control | Git & GitHub |

## Assignment Implementation & Technical Highlights

The assignment focuses on applying Django's core development concepts to extend an existing restaurant web application with database-driven menu functionality.

- **Database Modelling** — Django models and migrations for storing restaurant menu items, prices and descriptions.
- **Django ORM** — Retrieval and organisation of menu records from the SQLite database.
- **Dynamic URL Routing** — Parameterised URLs for accessing individual menu item pages.
- **Views & Templates** — Dynamic content rendering using Django's template language and template inheritance.
- **Django Administration** — Management of restaurant menu records through Django's built-in administrative interface.

Additional improvements were introduced during repository preparation to support secure configuration and reproducibility:

- Environment-based secret key management using `python-dotenv`.
- Dependency management through `requirements.txt`.
- Git exclusions for sensitive information and generated files.
- A JSON database fixture to reproduce the sample restaurant menu without distributing the original local database.

## Running Locally

### 1. Clone the repository

```bash
git clone https://github.com/RyugaV3/coursera-meta-little-lemon-django.git
cd coursera-meta-little-lemon-django
```

### 2. Create a virtual environment

Python 3.12 or newer is required for the specified Django version.

```bash
python -m venv .venv
```

Activate the virtual environment.

Windows (Git Bash):

```bash
source .venv/Scripts/activate
```

macOS / Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure the environment

Generate a Django secret key:

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Create a `.env` file in the project root using `.env.example` as a reference and insert the generated secret key:

```dotenv
DJANGO_SECRET_KEY='your_generated_secret_key'
```

### 5. Initialise the database and load sample menu data

```bash
python manage.py migrate
python manage.py loaddata menu_data.json
```

### 6. Start the development server

```bash
python manage.py runserver
```

Visit [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser.

### Optional — Access Django Administration

Create a local administrator account:

```bash
python manage.py createsuperuser
```

Visit [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/) to manage restaurant menu records.

## Acknowledgements & Credits

### Meta Platforms, Inc.

Credit is given to **[Meta Platforms, Inc.](https://about.meta.com/)** for the original project concept, course curriculum, graded assessment, starter code, application structure, website design, templates and supporting visual assets.

### Coursera

Credit is given to **[Coursera](https://www.coursera.org/)** as the educational platform through which the course materials, practical exercises and graded assessment were delivered.

This repository showcases my completion of the assigned development tasks and the practical application of Django concepts acquired throughout Meta's professional certificate programme.

All original course materials and supplied assets retain their respective ownership. This is an educational coursework project and is not an official commercial product of Meta Platforms, Inc.

---

Assignment completed by [Joshua Chong](https://github.com/RyugaV3).

