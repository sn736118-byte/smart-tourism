# smart-tourism
# 🌍 Smart Tourism Management System

## 📌 Project Overview

The **Smart Tourism Management System** is a web-based application developed to make travel planning and tourism management easier. It allows users to explore tourist destinations, view hotels, browse travel packages, register accounts, book trips, and manage their bookings.

The system provides a user-friendly interface with a separate admin dashboard for managing tourism-related information.

## 🎯 Objectives

- To simplify travel planning and booking.
- To provide information about tourist destinations.
- To help users explore hotels and travel packages.
- To manage customer details and travel bookings.
- To provide an easy and user-friendly booking experience.

## 🛠️ Technologies Used

### Frontend
- React.js
- JavaScript
- HTML
- CSS
- Vite
- React Router DOM
- Axios

### Backend
- Python
- Django
- Django REST Framework

### Database
- SQLite

### Development Tools
- Visual Studio Code
- Node.js
- Python

## ✨ Main Features

1. **Home Page** – Displays the tourism website introduction and featured destinations.
2. **About Page** – Provides information about the tourism system.
3. **Login and Signup** – Allows users to register and log in.
4. **Tour Packages** – Displays available travel packages and their details.
5. **Hotel Booking** – Provides hotel information and accommodation details.
6. **Gallery** – Displays images of different tourist destinations.
7. **Services** – Shows the tourism services offered.
8. **Booking Management** – Allows users to register and manage travel bookings.
9. **Payment Page** – Provides a payment interface for bookings.
10. **Dashboard** – Provides administrative information and management features.
11. **Contact Page** – Allows users to send enquiries and messages.

## 📂 Project Structure

```text
project-smarttourism/
│
├── frontend/
│   ├── public/
│   │   └── images/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
├── tourism/
│   ├── migrations/
│   ├── models.py
│   ├── views.py
│   ├── serializers.py
│   ├── api_views.py
│   ├── api_urls.py
│   └── urls.py
│
├── travel/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── manage.py
└── db.sqlite3
```

## ⚙️ Installation and Setup

### 1. Clone or Download the Project

Download the project and extract the ZIP file.

### 2. Backend Setup

Open the project folder in VS Code.

Open the terminal and run:

```bash
cd project-smarttourism
```

Create a virtual environment:

```bash
python -m venv env
```

Activate the environment on Windows:

```bash
env\Scripts\activate
```

Install the required packages:

```bash
pip install django djangorestframework django-cors-headers pillow
```

Run database migrations:

```bash
python manage.py migrate
```

Start the Django backend server:

```bash
python manage.py runserver
```

Backend URL:

```text
http://127.0.0.1:8000/
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install frontend dependencies:

```bash
npm install
```

Start the React development server:

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173/
```

## 🔗 API Endpoints

The project provides REST API endpoints for managing tourism information.

| API Endpoint | Description |
|---|---|
| `/api/login/` | User login |
| `/api/signup/` | User registration |
| `/api/customers/` | Customer management |
| `/api/packages/` | Travel package management |
| `/api/bookings/` | Booking management |
| `/api/hotels/` | Hotel management |
| `/api/payments/` | Payment management |
| `/api/admin-login/` | Admin login |

## 🗄️ Database Models

The project contains the following main database models:

- **Customer:** Stores customer information.
- **Package:** Stores travel package details.
- **Booking:** Stores customer booking information.
- **Hotel:** Stores hotel details.
- **Payment:** Stores payment information.
- **Contact:** Stores customer enquiries.

## 🚀 Future Enhancements

- Integration with real-time payment gateways.
- Live flight and hotel availability.
- Google Maps integration.
- AI-based travel recommendations.
- Real-time booking notifications.

## 👩‍💻 Conclusion

The Smart Tourism Management System provides a simple and convenient platform for exploring destinations, viewing hotels, booking travel packages, and managing tourism activities. It combines modern frontend and backend technologies to deliver an organized and user-friendly tourism experience.
