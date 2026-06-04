# 🛒 MERN E-Commerce Store

<div align="center">

![MERN](https://img.shields.io/badge/MERN-Full%20Stack-green)
![Node.js](https://img.shields.io/badge/Node.js-Backend-success)
![React](https://img.shields.io/badge/React-Frontend-blue)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-green)
![Express](https://img.shields.io/badge/Express.js-API-lightgrey)
![License](https://img.shields.io/badge/License-MIT-yellow)

### Modern Full Stack E-Commerce Platform

Built with MongoDB, Express.js, React.js, Node.js

</div>

---

# 📸 Project Preview

## Home Page

```text
┌─────────────────────────────────────────────┐
│ LOGO    Search Products        Cart (3)     │
├─────────────────────────────────────────────┤
│                                             │
│         HERO BANNER / SLIDER                │
│                                             │
├─────────────────────────────────────────────┤
│ Featured Products                           │
│                                             │
│ [📦] [📦] [📦] [📦]                         │
│                                             │
└─────────────────────────────────────────────┘
```

## Product Page

```text
┌───────────────┬─────────────────────────────┐
│ Product Image │ Product Name                │
│               │ ⭐⭐⭐⭐⭐                    │
│               │ Price: $99                  │
│               │                             │
│               │ [Add To Cart]               │
└───────────────┴─────────────────────────────┘
```

---

# 🚀 Features

## 👤 User Features

- User Registration
- User Login
- JWT Authentication
- Profile Management
- Password Reset
- Wishlist
- Product Search
- Product Filtering
- Product Sorting
- Shopping Cart
- Checkout System
- Order Tracking
- Product Reviews
- Product Ratings

---

## 🛍️ Product Features

- Product Listing
- Product Details
- Product Categories
- Product Variants
- Inventory Management
- Stock Tracking
- Related Products
- Featured Products
- Best Sellers

---

## 💳 Payment Features

- Stripe Integration
- PayPal Integration
- Cash On Delivery
- Secure Checkout
- Payment History

---

## 📦 Order Management

- Create Order
- View Orders
- Cancel Orders
- Return Requests
- Invoice Generation
- Order Status Updates

---

## 🔐 Authentication & Security

- JWT Authentication
- Protected Routes
- Role Based Access
- Password Hashing (bcrypt)
- Input Validation
- Rate Limiting
- Secure API Endpoints

---

# 👨‍💼 Admin Dashboard

### Dashboard Overview

```text
┌───────────────────────────────┐
│ Total Sales    : $12,500      │
│ Total Orders   : 350          │
│ Total Users    : 1,250        │
│ Total Products : 450          │
└───────────────────────────────┘
```

### Admin Modules

- Dashboard Analytics
- Product Management
- Category Management
- User Management
- Order Management
- Coupon Management
- Banner Management
- Review Moderation
- Inventory Management

---

# 🏗️ Tech Stack

## Frontend

- React.js
- Redux Toolkit
- React Router
- Axios
- Tailwind CSS
- Material UI

## Backend

- Node.js
- Express.js
- JWT
- Bcrypt
- Multer

## Database

- MongoDB
- Mongoose

## DevOps

- Git
- GitHub
- Docker
- Render
- Vercel

---

# 📁 Project Structure

```bash
mern-ecommerce/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── redux/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── layouts/
│   │   └── routes/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   └── uploads/
│
├── docs/
├── screenshots/
├── .env
├── package.json
└── README.md
```

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/mern-ecommerce.git

cd mern-ecommerce
```

## Install Dependencies

### Backend

```bash
cd backend

npm install
```

### Frontend

```bash
cd frontend

npm install
```

---

# 🔑 Environment Variables

Create `.env` file inside backend:

```env
PORT=5000

MONGO_URI=your_mongodb_uri

JWT_SECRET=your_secret

STRIPE_SECRET_KEY=your_stripe_key

PAYPAL_CLIENT_ID=your_paypal_id

NODE_ENV=development
```

---

# ▶️ Run Application

### Backend

```bash
npm run server
```

### Frontend

```bash
npm run dev
```

### Full Project

```bash
npm run dev
```

---

# 🔄 Application Flow

```text
User
 │
 ▼
Frontend (React)
 │
 ▼
API Requests
 │
 ▼
Express Server
 │
 ▼
MongoDB Database
 │
 ▼
Response
 │
 ▼
Frontend UI
```

---

# 📊 Database Models

## User

```javascript
{
  name,
  email,
  password,
  role,
  avatar
}
```

## Product

```javascript
{
  name,
  description,
  category,
  brand,
  price,
  stock,
  images,
  ratings
}
```

## Order

```javascript
{
  user,
  orderItems,
  shippingAddress,
  paymentInfo,
  totalPrice,
  orderStatus
}
```

---

# 🎯 Future Features

- AI Product Recommendations
- Multi Vendor Marketplace
- Live Chat Support
- Mobile App
- Affiliate System
- Reward Points
- Dark Mode
- PWA Support
- Multi Language Support

---

# 📈 Roadmap

- [x] Project Setup
- [x] Authentication
- [ ] Product Management
- [ ] Shopping Cart
- [ ] Payment Integration
- [ ] Order System
- [ ] Admin Dashboard
- [ ] Deployment

---

# 🤝 Contributing

1. Fork Repository
2. Create Feature Branch

```bash
git checkout -b feature/new-feature
```

3. Commit Changes

```bash
git commit -m "Add new feature"
```

4. Push Changes

```bash
git push origin feature/new-feature
```

5. Open Pull Request

---

# ⭐ Support

If you like this project, don't forget to give it a ⭐ on GitHub.

---

# 📜 License

MIT License © 2026

---

<div align="center">

### Made with ❤️ using MERN Stack

</div>