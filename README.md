# Little Lemon Back-End Capstone Project

A Django & Django REST Framework back-end application for the Little Lemon restaurant, connected to a MySQL database with token-based authentication.

## API Endpoints to Test

* **Home Page (Static HTML):** `/restaurant/`
* **User Registration (Djoser):** `/auth/users/`
* **Token Authentication (Login):** `/api-token-auth/` or `/auth/token/login/`
* **Menu Items (GET, POST):** `/restaurant/menu/`
* **Single Menu Item (GET, PUT, DELETE):** `/restaurant/menu/<int:pk>`
* **Table Bookings (GET, POST, PUT, DELETE - Requires Token):** `/restaurant/booking/tables/`
