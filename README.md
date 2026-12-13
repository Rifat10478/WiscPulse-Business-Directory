# 🌐 WiscPulse – Business Directory

<p align="center">
  <b>A Modern Business Directory & Local Discovery Platform</b>
  <br />
  Discover local businesses, explore services, and connect with business owners.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Django-Framework-092E20?logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white" />
  <img src="https://img.shields.io/badge/HTML5-Markup-E34F26?logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-Styling-1572B6?logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black" />
</p>

<p align="center">
  <a href="https://github.com/Rifat10478/WiscPulse-Business-Directory">
    💻 GitHub Repository
  </a>
  &nbsp; • &nbsp;
  <a href="https://github.com/Rifat10478">
    👨‍💻 Developer Profile
  </a>
  &nbsp; • &nbsp;
  <a href="https://www.linkedin.com/in/mdislamulhaquerifat/">
    💼 LinkedIn
  </a>
</p>

---

## 📌 About The Project

**WiscPulse Business Directory** is a web-based platform designed to help users discover local businesses, explore services, and connect with business owners through an organized digital directory.

Built with **Python and Django**, the platform provides a centralized system for managing business listings, categories, events, news, and customer reviews.

Business owners can manage their profiles and business information through dedicated dashboard functionality, while administrators can manage platform content and business listings.

The project focuses on creating a user-friendly experience for discovering local businesses and providing business owners with an organized online presence.

## ✨ Key Features

### 🏢 Business Directory
- Browse local business listings.
- Explore businesses by category.
- View individual business details.
- Discover business information and services.
- Organized business listing management.

### 👤 User Authentication
- User registration and login.
- Secure authentication using Django.
- User account management.
- Business owner profiles.

### 📊 Business Owner Dashboard
- Dedicated business owner dashboard.
- Manage business information.
- Update business profiles.
- Track business listing status.
- Manage owner profile information.

### 🔄 Business Listing Management
- Active business listings.
- Pending business listings.
- Inactive business listings.
- Organized listing management.

### 🗂️ Category Management
- Manage business categories.
- Organize businesses by category.
- Improve business discovery.

### 📅 Events & News
- Event management.
- Publish and manage news.
- Display relevant community information.

### ⭐ Reviews
- Business review management.
- Display customer feedback.
- Help users explore business experiences.

### ⚙️ Administration
- Django administration panel.
- Manage users and business information.
- Manage categories, events, and news.
- Centralized content management.

## 🛠️ Technologies Used

### Backend

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Django | Backend Web Framework |
| Django REST Framework | REST API Toolkit |
| SQLite | Database |
| Django ORM | Database Operations |

### Frontend

| Technology | Purpose |
|---|---|
| HTML5 | Page Structure |
| CSS3 | Styling |
| Bootstrap 5 | Responsive UI Framework |
| JavaScript | Interactive Functionality |

### Additional Tools

- Pillow – Image Processing
- Git & GitHub – Version Control
- Visual Studio Code – Development Environment
- MySQL Support – Database Configuration Option

## 📸 Screenshots

Explore the main interfaces of WiscPulse Business Directory.

### 🏠 1. Homepage

<!-- Add homepage screenshot here -->

![Homepage](screenshots/homepage.png)

### 🏢 2. Business Directory

<!-- Add business listing screenshot here -->

![Business Directory](screenshots/business-directory.png)

### 🔍 3. Business Details

<!-- Add business details screenshot here -->

![Business Details](screenshots/business-details.png)

### 🗂️ 4. Business Categories

<!-- Add categories screenshot here -->

![Business Categories](screenshots/categories.png)

### 👤 5. User Login & Registration

<!-- Add authentication screenshot here -->

![Login and Registration](screenshots/authentication.png)

### 📊 6. News

<!-- Add owner dashboard screenshot here -->

![Owner Dashboard](screenshots/News.png)


### 📅 7. Events

<!-- Add events and news screenshot here -->

![Events and News](screenshots/events.png)

> **Note:** Replace the placeholder images with actual screenshots from your application.

## 📂 Project Structure

```text
WiscPulse-Business-Directory/
│
├── apps/
│   ├── accounts/
│   ├── businesses/
│   ├── categories/
│   ├── events/
│   ├── news/
│   ├── reviews/
│   └── pages/
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── media/
│
├── static/
│
├── templates/
│
├── manage.py
├── requirements.txt
├── db.sqlite3
│
├── screenshots/
│   ├── homepage.png
│   ├── business-directory.png
│   ├── business-details.png
│   ├── categories.png
│   ├── authentication.png
│   ├── owner-dashboard.png
│   ├── owner-profile.png
│   └── events-news.png
│
└── README.md
```

## ⚙️ Installation & Setup

Follow these steps to run WiscPulse locally.

### Prerequisites

Make sure you have installed:

- Python 3.x
- pip
- Git
- Visual Studio Code (recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/Rifat10478/WiscPulse-Business-Directory.git

cd WiscPulse-Business-Directory
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

### 3. Activate the Virtual Environment

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Create a Superuser

```bash
python manage.py createsuperuser
```

Follow the instructions to create your administrator account.

### 7. Run the Development Server

```bash
python manage.py runserver
```

Open your browser and visit:

**Application:**

`http://127.0.0.1:8000/`

**Django Admin:**

`http://127.0.0.1:8000/admin/`

## 🗄️ Database

WiscPulse uses Django's ORM for database operations.

The development setup uses **SQLite** as the default database.

The project also includes MySQL-related dependencies for alternative database configuration.

## 🎯 Project Goals

This project demonstrates practical development skills in:

- Python and Django web development.
- Database design and management.
- Django authentication and user management.
- CRUD operations.
- Business listing management.
- Responsive web design with Bootstrap 5.
- Template-based frontend development.
- Building real-world web applications.

## 🔮 Future Improvements

- Advanced business search and filtering.
- Interactive maps and location-based discovery.
- Business ratings and review improvements.
- Business analytics dashboard.
- Email notifications.
- Business verification system.
- Improved mobile experience.
- Advanced reporting and analytics.

## 👨‍💻 Developer

**MD. Islamul Haque Rifat**

Full-Stack Developer

Passionate about building modern web applications, solving real-world problems, and creating useful digital experiences.

### Connect With Me

- 💻 GitHub: [@Rifat10478](https://github.com/Rifat10478)
- 💼 LinkedIn: [MD. Islamul Haque Rifat](https://www.linkedin.com/in/mdislamulhaquerifat/)

---

<p align="center">
  ⭐ If you like this project, consider giving the repository a star!
  <br /><br />
  <b>Developed with ❤️ by MD. Islamul Haque Rifat</b>
</p>
