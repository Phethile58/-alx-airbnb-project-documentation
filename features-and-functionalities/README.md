# Airbnb Clone Backend - Features and Functionalities

This directory contains the documentation for the **Airbnb Clone backend** features and functionalities.  
It includes a diagram that highlights the core modules, technical requirements, and non-functional requirements needed to build the system.

## 📌 Contents
- `airbnb_backend_features.png`: A visual diagram of all backend features and requirements.

## 🔑 Key Features Covered
- **User Management**
  - Registration (Guest/Host)
  - Login (Email, OAuth, JWT)
  - Profile management
- **Property Listings**
  - Add, edit, delete property details
- **Search & Filtering**
  - Location, price, guests, amenities, pagination
- **Booking System**
  - Creation, cancellation, status tracking
- **Payments**
  - Secure gateways (Stripe/PayPal), payouts, multi-currency
- **Reviews & Ratings**
  - Guests leave reviews, hosts respond
- **Notifications**
  - Email and in-app updates
- **Admin Dashboard**
  - Manage users, listings, bookings, payments

## 🛠️ Technical Requirements
- RESTful APIs, JWT authentication, role-based access control
- PostgreSQL/MySQL database
- File storage for images (AWS S3, Cloudinary)
- Email notifications via SendGrid/Mailgun
- Error handling and logging

## 🚀 Non-Functional Requirements
- Scalability and modular architecture
- Security (encryption, rate limiting)
- Performance optimization (Redis caching, query optimization)
- Automated testing (pytest)

---

📌 Use this diagram and documentation as a reference while building the backend.
