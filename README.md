# Pulse — Social Media Platform

A premium, modern social media platform designed for seamless user interaction, real-time feedback, and dynamic visual transitions.

[![Project Version](https://img.shields.io/badge/version-1.0.0-emerald.svg)](#)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](#)
[![Status](https://img.shields.io/badge/status-active-success.svg)](#)

---

## 📖 Overview

**Pulse** is a lightweight social networking platform that solves the complexity of heavy frontend frameworks by combining a robust Django REST Framework backend with a high-performance, single-page Vanilla JavaScript frontend. Pulse features a modern visual design, dynamic micro-animations, and instant user interface responsiveness.

---

## ✨ Features

- **Authentication & Persistence**: 
  - Dynamic Sign In/Sign Up forms.
  - Interactive password visibility toggler.
  - Secure Token-based authentication saved in browser storage.
  - Automatic localStorage key migration from legacy applications (`alpha_*` to `pulse_*`).
- **Engaging Feed & Posts**:
  - Twin-filter feeds: View **All Posts** from everyone or only posts from people you **Follow**.
  - Interactive compositing area with live, dynamically coloring 500-character limits.
  - Likes system with a bouncy heart animation effect.
  - Dynamic post deletion with automatic sliding visual fade-out transitions.
- **Robust Comment System**:
  - Clean drop-down comment threads displaying author avatars, handles, and times.
  - Quick commenting submitting via the Enter key or the Send button.
  - Direct comment deletion with instant comment count updates.
- **Polished Profiles**:
  - Live statistical trackers for Posts, Followers, and Following.
  - Seamless inline editing for bio and email details through custom modal overlays.
  - Smart stateful Follow/Unfollow toggles with immediate state changes.
- **Smart Search & Suggestions**:
  - Real-time search with a built-in debouncer (300ms) to protect server resources.
  - Interactive sidebar offering quick follow options for suggested users.
- **Premium UX System**:
  - Fully responsive layout adapting down to dynamic bottom navigation bars on mobile.
  - Centralized, connection-resilient API wrapper with safe network disconnect traps.
  - Keyboard listeners allowing modals to be shut instantly via the **Escape** key.
  - Custom, beautiful dialog confirmation overlays replacing basic browser popup windows.

---

## 🛠️ Tech Stack

- **Frontend**:
  - Vanilla HTML5 & CSS3 variables for rich styling, gradients, and custom layouts.
  - Vanilla ES6 JavaScript for single-page state, events, and dynamic DOM rendering.
  - Google Fonts (`Inter` and `Playfair Display`).
- **Backend**:
  - Django (v5.2.14) & Django REST Framework (v3.17.1).
  - `django-cors-headers` (v4.9.0) for cross-origin network orchestration.
  - `Pillow` for static and media image uploading backend logic.
  - `mssql-django` for database connection with MS SQL Server.
- **Database**:
  - Microsoft SQL Server LocalDB.

---

## 📋 System Requirements

- **Python**: version 3.10 or higher.
- **Microsoft SQL Server LocalDB** or standard SQL Server instance running locally.
- **ODBC Driver 17 for SQL Server** installed on the host system.
- Modern web browser (Chrome, Firefox, Safari, Edge).

---

## 🚀 Installation & Setup

Follow these steps to set up and run the project locally on your machine:

### 1. Database Setup
Ensure that SQL Server LocalDB is running and create a database named `SocialMediaDB`. 
You can run this inside SQL CMD or SQL Server Management Studio (SSMS):
```sql
CREATE DATABASE SocialMediaDB;
```

### 2. Backend Installation
Open your terminal inside the `backend` folder:
```bash
# Clone the repository and navigate to backend
cd backend

# Create a virtual environment
python -m venv venv

# Activate the virtual environment (Windows Powershell)
.\venv\Scripts\Activate.ps1

# Install requirements
pip install -r requirements.txt

# Run database migrations
python manage.py migrate

# Create a superuser account (Optional)
python manage.py createsuperuser

# Start the Django development server
python manage.py runserver
```

The API will now be active at `http://localhost:8000/`.

### 3. Frontend Startup
Since the frontend is a Vanilla HTML/CSS/JS application, there are no dependencies to install. 
Simply navigate to the `frontend` folder and run it:
- On Windows, you can double-click [index.html](file:///c:/Users/Ent.%20Mina%20Ashraf/Desktop/CodeAlpha%20Projects/Social%20Media/frontend/index.html) to open it in a browser, or run a local server:
```bash
# Using Python to host locally:
cd frontend
python -m http.server 3000
```
Open your browser and navigate to `http://localhost:3000`.

---

## 📂 Project Structure

```
Social Media/
│
├── frontend/
│   └── index.html         # Main SPA interface (HTML structure, styling, JS logic)
│
└── backend/
    ├── manage.py          # Django management script
    ├── requirements.txt   # Python dependencies
    │
    ├── core/              # Main configuration folder
    │   ├── settings.py    # Database configurations, CORS settings
    │   └── urls.py        # Central URL routes mapping
    │
    └── api/               # API Application logic
        ├── models.py      # Database Schema Models (User, Post, Comment)
        ├── serializers.py # Serialization & validation configurations
        ├── views.py       # API Endpoint Handlers (Logic controllers)
        └── urls.py        # Nested API routes list
```

---

## ⚙️ Environment Configurations

The application runs out of the box using default developer variables configured directly in the files. For production deployment, you must move these to a secure environment file:

### Backend Variables (`[TODO: Add here]`)
Create a `.env` file in the `backend` directory to manage:
- `SECRET_KEY`: Keep this secret in production. Currently: `'django-insecure-change-this-in-production-use-env-variable'`
- `DEBUG`: Set to `False` in production. Currently: `True`
- `DB_NAME`: Database Name. Currently: `'SocialMediaDB'`
- `DB_HOST`: Host Address. Currently: `'(localdb)\MSSQLLocalDB'`

### Frontend Variables
Open [index.html](file:///c:/Users/Ent.%20Mina%20Ashraf/Desktop/CodeAlpha%20Projects/Social%20Media/frontend/index.html) and locate the config section at line 804:
- `API`: Base API URL address. Currently: `'http://localhost:8000/api'`

---

## 📡 API Reference

### Authentication Endpoints
- `POST /api/auth/register/` - Registers a new user account.
- `POST /api/auth/login/` - Issues a Token for authenticated login.
- `POST /api/auth/logout/` - Deletes user session token.

### User & Profile Endpoints
- `GET /api/me/` - Retrieves active user details.
- `PUT/PATCH /api/me/update/` - Modifies active user bio or email details.
- `GET /api/users/search/?q=` - Searches registered users.
- `GET /api/users/<str:username>/` - Fetches specific profile details.
- `POST /api/users/<str:username>/follow/` - Toggles follow/unfollow status.

### Post & Interaction Endpoints
- `GET /api/feed/` - Loads public post feed.
- `GET /api/home/` - Loads posts from accounts you follow + own posts.
- `POST /api/posts/` - Publishes a text post (max 500 chars).
- `GET /api/posts/<int:pk>/` - Retrieves specific post details.
- `DELETE /api/posts/<int:pk>/` - Removes a post (owner only).
- `POST /api/posts/<int:pk>/like/` - Toggles like status on a post.
- `POST /api/posts/<int:pk>/comments/` - Adds a comment to a post.
- `DELETE /api/comments/<int:pk>/` - Deletes comment (comment author only).

---

## 🤝 Contributing

Contributions make the open-source community an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
