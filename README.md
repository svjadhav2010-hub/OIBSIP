# 🍕 PizzaHub – Full Stack Pizza Delivery & Inventory Management System

> **Oasis Infobyte Internship – Web Development & Designing (Level 3)**
>
> **Task:** Pizza Delivery Full-Stack Application

---

# 📌 Overview

PizzaHub is a production-style full-stack pizza ordering platform developed as part of the Oasis Infobyte Web Development Internship (Level 3).

The application provides separate dashboards for **Customers** and **Administrators**, enabling secure authentication, custom pizza ordering, inventory management, real-time order tracking, online payment integration, and automated inventory alerts.

The project follows a modern MERN architecture and demonstrates authentication, REST APIs, database management, real-time communication, scheduled jobs, and payment gateway integration.

---

# 🚀 Features

## 👤 User Module

### Authentication

* User Registration
* Email Verification
* Secure Login
* JWT Authentication
* Forgot Password
* Password Reset via Email
* Protected Routes
* Logout

---

### Dashboard

* Browse Available Pizzas
* View Pizza Categories
* Popular Items
* Search Pizza
* Filter by Category

---

### Custom Pizza Builder

Users can completely customize their pizza.

### Step 1

Choose Pizza Base

* Thin Crust
* Hand Tossed
* Cheese Burst
* Whole Wheat
* Stuffed Crust

### Step 2

Choose Sauce

* Tomato
* BBQ
* White Sauce
* Pesto
* Garlic Butter

### Step 3

Choose Cheese

* Mozzarella
* Cheddar
* Parmesan
* Vegan Cheese
* Mixed Cheese

### Step 4

Choose Vegetables

* Onion
* Capsicum
* Tomato
* Corn
* Mushroom
* Jalapeno
* Olive
* Paneer
* Broccoli
* Spinach

---

### Order Summary

Displays

* Pizza Preview
* Quantity
* Item Price
* Taxes
* Delivery Charges
* Grand Total

---

### Online Payment

Integrated with

**Razorpay Test Mode**

Payment Status

* Success
* Failed
* Pending

---

### Order Tracking

Real-time Order Status

```
Order Received
      ↓
Preparing
      ↓
In Kitchen
      ↓
Ready
      ↓
Out For Delivery
      ↓
Delivered
```

Updates automatically without refreshing the page.

---

## 👨‍💼 Admin Module

Separate Admin Login

Admin registration is disabled.

---

### Inventory Management

Manage

* Pizza Bases
* Sauces
* Cheese
* Vegetables

Functions

* Add Stock
* Edit Stock
* Delete Stock
* Update Quantity

---

### Automatic Stock Management

Whenever an order is placed

* Inventory decreases automatically
* Database updates instantly

Example

```
Thin Crust : 120

↓

Customer Orders

↓

Thin Crust : 119
```

---

### Low Stock Notification

Uses **Node Cron**

Automatically checks inventory every hour.

If stock falls below threshold

```
< 20 units
```

An email notification is sent to the administrator.

---

### Order Management

Admin can

* View All Orders
* Update Order Status
* Accept Orders
* Reject Orders
* Mark as Preparing
* Mark as Delivered

User dashboard updates instantly.

---

# 💻 Technology Stack

## Frontend

* React.js
* React Router DOM
* Axios
* Redux Toolkit
* Tailwind CSS
* React Icons
* Socket.io Client

---

## Backend

* Node.js
* Express.js
* JWT Authentication
* Bcrypt
* Nodemailer
* Node Cron
* Multer

---

## Database

MongoDB

Mongoose ODM

---

## Payment Gateway

Razorpay Test API

---

## Real-Time Communication

Socket.io

---

## Email Service

Nodemailer

SMTP

---

# 📂 Project Structure

```
PizzaHub/

│
├── client/
│   ├── public/
│   ├── src/
│   │
│   ├── assets/
│   ├── components/
│   ├── pages/
│   ├── layouts/
│   ├── redux/
│   ├── hooks/
│   ├── services/
│   ├── utils/
│   ├── App.jsx
│   └── main.jsx
│
├── server/
│   ├── config/
│   ├── middleware/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── services/
│   ├── cron/
│   ├── sockets/
│   ├── utils/
│   ├── uploads/
│   └── server.js
│
├── README.md
├── package.json
└── .env.example
```

---

# 🔐 Security Features

* JWT Authentication
* Password Hashing using Bcrypt
* Protected API Routes
* Role-Based Authorization
* Secure Cookies
* Input Validation
* XSS Protection
* MongoDB Injection Protection
* Helmet Middleware
* Rate Limiting
* CORS Protection

---

# 📦 Database Collections

```
Users

Admins

Pizzas

Ingredients

Inventory

Orders

Payments

PasswordTokens

Notifications
```

---

# ⚙ Environment Variables

Backend

```
PORT=

MONGO_URI=

JWT_SECRET=

JWT_EXPIRE=

EMAIL_USER=

EMAIL_PASSWORD=

RAZORPAY_KEY_ID=

RAZORPAY_SECRET=

CLIENT_URL=
```

Frontend

```
VITE_API_URL=

VITE_RAZORPAY_KEY=
```

---

# 🛠 Installation

## Clone Repository

```
git clone https://github.com/svjadhav2010-hub/OIBSIP.git
```

---

## Backend

```
cd server

npm install

npm run dev
```

---

## Frontend

```
cd client

npm install

npm run dev
```

---

# 📱 Screens

* Landing Page
* Register
* Login
* Forgot Password
* Dashboard
* Pizza Builder
* Cart
* Checkout
* Razorpay Payment
* User Orders
* Admin Dashboard
* Inventory
* Manage Orders
* Profile
* Settings

---

# 🔄 Workflow

```
User Registration

↓

Email Verification

↓

Login

↓

Browse Pizza

↓

Customize Pizza

↓

Cart

↓

Checkout

↓

Payment

↓

Order Created

↓

Inventory Updated

↓

Admin Receives Order

↓

Order Status Updated

↓

User Receives Live Updates
```

---

# 🧪 Testing

Tested for

* User Registration
* Login
* JWT Authentication
* Password Reset
* Payment Flow
* Inventory Update
* Email Notification
* Order Tracking
* Admin Operations
* Responsive Design

---

# 🎯 Learning Outcomes

This project demonstrates practical knowledge of

* MERN Stack Development
* REST API Development
* Authentication & Authorization
* MongoDB Database Design
* Payment Gateway Integration
* Email Automation
* Scheduled Jobs
* WebSocket Communication
* State Management
* Secure Backend Development
* Production Folder Structure

---

# 📸 Demo

A complete demonstration video showcases

* User Registration
* Login
* Pizza Customization
* Checkout
* Razorpay Payment
* Order Tracking
* Admin Dashboard
* Inventory Updates
* Low Stock Email Notification
* Real-Time Status Changes

---

# 📄 License

This project is developed for educational purposes as part of the Oasis Infobyte Web Development Internship Program.

---

# 👨‍💻 Author

**Swayam Vijay Jadhav**

MERN Stack Developer

GitHub: https://github.com/svjadhav2010-hub

LinkedIn: https://www.linkedin.com/in/swayam-jadhava15b1397/
