# 🍽️ Restaurant Management System API

## 📌 Overview

This project is a **Restaurant Management System API** designed to manage all core functionalities of a restaurant platform.
It follows a **modular and scalable architecture** and includes advanced features like authentication, file uploads, email services, and real-time chat.

---

## 🚀 Features

* 👤 User Authentication & Authorization
* 🛒 Cart Management System
* 🍔 Meals & Sub-Meals Handling
* 📂 Categories & Brands Organization
* 💬 Real-time Chat System
* ☁️ Image Upload with Cloud Integration
* 📧 Email Services
* 🔐 Secure Middleware Handling
* ⚙️ Clean & Scalable Architecture

---

## 🏗️ Project Structure

### 📦 Modules

* **User Module**
  Handles user registration, login, and profile management.

* **Category Module**
  Organizes meals into categories.

* **Brand Module**
  Manages restaurant brands.

* **Meals Module**
  Handles meals CRUD operations.

* **Sub-Meals Module**
  Manages meal variations and add-ons.

* **Cart Module**
  Allows users to manage their cart.

* **Chat Module**
  Enables communication between user and ai restaurant.

---

## 🧩 Middlewares

* Authentication & Authorization
* Error Handling
* Request Validation

---

## ⚙️ Core Utilities & Services

* **asyncHandler.js**
  Handles async errors to avoid repetitive try/catch blocks.

* **cloudinary.js**
  Manages image uploads to Cloudinary.

* **hash_verify.js**
  Handles password hashing and verification (e.g., bcrypt).

* **multer.js**
  Handles file uploads (images, etc.).

* **nodemailer.js**
  Sends emails (e.g., verification, notifications).

* **bootstrap.js**
  Initializes the app (DB connection, server setup, configs).

---

## 🛠️ Technologies Used

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT Authentication
* Cloudinary
* Multer
* Nodemailer

---

## 🔑 Authentication

The system uses **JWT (JSON Web Token)** to secure endpoints and manage sessions.

---

## 📡 API Functionalities

* User Registration & Login
* CRUD Operations for Meals & Categories
* Brand Management
* Cart Operations (Add / Remove / Update)
* Sub-Meals Handling
* File Upload (Images)
* Email إرسال (Verification / Notifications)
* Chat System

---

## ⚙️ Installation & Setup

```bash id="setup123"
# Clone the repository
git clone <your-repo-link>

# Navigate to project folder
cd restaurant-system

# Install dependencies
npm install

# Run the project
npm run dev
```

---

## 🌍 Environment Variables

Create a `.env` file and add:

```env id="env123"
PORT=your_port
MONGO_URI=your_database_url
JWT_SECRET=your_secret_key
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
EMAIL_USER=your_email
EMAIL_PASS=your_password
```

---

## 📈 Future Improvements

* Payment Integration 💳
* Order Management System 🧾
* Admin Dashboard 📊
* Push Notifications 🔔

---

## 👨‍💻 Author

Developed as part of a Backend Training Project.

---

## ⭐ Notes

This project demonstrates:

* Scalable backend structure
* Clean modular architecture
* Integration with third-party services
* Real-world restaurant system features

---
