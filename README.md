## Week 14 – Django Templates Laboratory Activity

**Student Name:** Althea Chua  
**Block:** 3.1BSIT  
**Activity:** Week 14 Activity

## Project Description

Campus Portal is a simple web application developed using Django. It provides a central place where students can access important academic information and campus resources.

The project demonstrates the use of Django templates, template inheritance, static files, and CSS styling to create an organized and user-friendly website.

## Objectives

- Understand how Django templates work.
- Apply template inheritance using `base.html`.
- Organize HTML files using Django template directories.
- Configure and use static files in Django.
- Apply CSS to improve the website's appearance.
- Create a consistent layout across multiple pages.

## Technologies Used

- Python
- Django
- HTML5
- CSS3
- Visual Studio Code

## Project Structure

```text
campus_portal/
│
├── manage.py
│
├── campus_portal/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── portal/
│   ├── migrations/
│   ├── templates/
│   │   └── portal/
│   │       ├── base.html
│   │       └── home.html
│   │
│   ├── static/
│   │   └── portal/
│   │       └── css/
│   │           └── style.css
│   │
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   └── views.py
│
└── README.md
```

## Screenshots

### Home Page

<img src="campus_portal/screenshots/home.png" alt="Campus Portal Home Page" width="500"/>

### About Page

<img src="campus_portal/screenshots/about.png" alt="Campus Portal About Page" width="500"/>

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd campus_portal
```

### 3. Install Django

```bash
python -m pip install django
```

### 4. Apply Database Migrations

```bash
python manage.py migrate
```

### 5. Run the Development Server

```bash
python manage.py runserver
```

### 6. Open the Website

Visit the following address in your browser:

```text
http://127.0.0.1:8000/
```

## Features

- Organized website layout using Django templates.
- Reusable base template through template inheritance.
- Static CSS styling.
- Structured HTML templates.
- Campus portal homepage.

## Learning Outcomes

Through this activity, I learned how to create and organize Django templates, use template inheritance, configure static files, and apply CSS styling to a Django web application.

I also gained experience in organizing a Django project and preparing its source code for version control using Git and GitHub.
