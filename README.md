# 🌾 FarmBasket – React Frontend

### Online Agricultural E-Commerce Platform

FarmBasket is a React.js-based frontend application developed to connect farmers directly with customers through an online agricultural marketplace.

The application provides an interactive and user-friendly interface where customers can browse and purchase agricultural products, farmers can manage their products and orders, and administrators can manage the platform.

---

## 🚀 Project Overview

FarmBasket aims to simplify the agricultural shopping experience by providing a digital platform for farmers and customers.

This repository contains the frontend implementation of the FarmBasket application, developed using React.js and modern frontend technologies.

---

## 🛠️ Technologies Used

- React.js
- JavaScript (ES6)
- HTML5
- CSS3
- Axios
- React Router DOM
- Context API
- Vite
- npm

---

## ✨ Features

### 👤 Customer Module
- Customer Registration
- Customer Login
- Browse Agricultural Products
- Search Products
- Filter Products by Category
- View Product Details
- Add Products to Cart
- Place Orders
- View My Orders
- Manage Customer Profile

### 👨‍🌾 Farmer Module
- Farmer Registration
- Farmer Login
- Farmer Dashboard
- Add New Products
- Upload Product Images
- Manage Products
- View Customer Orders
- Update Order Status

### 🛡️ Admin Module
- Admin Login
- Admin Dashboard
- User Management
- Farmer Management
- Product Management
- Category Management
- Order Management

---

## 📂 Project Structure

```text
FormBasket-fe/
│
├── public/
│
├── src/
│   ├── Components/
│   │   ├── CSS/
│   │   ├── CategoryCard.jsx
│   │   ├── Footer.jsx
│   │   ├── Navbar.jsx
│   │   └── ProductCard.jsx
│   │
│   ├── Context/
│   │   ├── AuthContext.jsx
│   │   ├── CartContext.jsx
│   │   ├── CategoryContext.jsx
│   │   ├── FarmerContext.jsx
│   │   └── ProductContext.jsx
│   │
│   ├── Data/
│   │
│   ├── Hooks/
│   │
│   ├── Pages/
│   │   ├── CSS/
│   │   ├── AdminDashboard.jsx
│   │   ├── FarmerDashboard.jsx
│   │   ├── FarmerLogin.jsx
│   │   ├── FarmerRegister.jsx
│   │   ├── Home.jsx
│   │   ├── Login.jsx
│   │   ├── Signup.jsx
│   │   └── ...
│   │
│   ├── Service/
│   │   ├── Api.js
│   │   └── ProductImageApi.js
│   │
│   ├── Utils/
│   │
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
│
├── index.html
├── package.json
└── vite.config.js
```

---

## ⚙️ Installation and Setup

### 1. Clone Repository

```bash
git clone https://github.com/Sunilrajsura2626/FarmBasket_React.git
```

### 2. Navigate to Project Folder

```bash
cd FarmBasket_React
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start Development Server

```bash
npm run dev
```

### 5. Open in Browser

```text
http://localhost:5173
```

---

## 🔗 Backend Integration

The React frontend communicates with the Spring Boot backend through REST APIs using Axios.

**Backend Technologies:**
- Java
- Spring Boot
- Spring Data JPA
- Spring Security
- JWT Authentication
- MySQL

**Backend API Base URL:**

```text
http://localhost:8080
```

Make sure the backend server and MySQL database are running before using the complete application.

---

## 🎯 Project Objective

The main objective of FarmBasket is to develop a user-friendly online marketplace that connects farmers and customers directly, making agricultural products easily accessible through a digital platform.

---

## 🔮 Future Enhancements

- Responsive UI Improvements
- Online Payment Integration
- Live Order Tracking
- Product Ratings and Reviews
- Email Notifications
- Enhanced User Experience

---

## 👨‍💻 Developer

**Project:** FarmBasket – React Frontend

**Frontend:** React.js

**Backend:** Spring Boot

**Database:** MySQL

**Repository:** FarmBasket_React

---

## 📄 License

This project is developed for educational and learning purposes.
