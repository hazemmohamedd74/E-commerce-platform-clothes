# E-commerce-
# 🛍️ E-Commerce Platform — Clothes

A full-featured back-end for a clothing e-commerce platform built with **Node.js**, **Express**, and **MongoDB**. Supports user authentication, product management, shopping cart, order tracking, and an admin dashboard.

---

## 🚀 Features

- **User Authentication** — Secure registration and login with JWT (AccessToken + RefreshToken)
- **Product Management** — Browse, search, and filter clothing products
- **Shopping Cart & Orders** — Add to cart, place orders, and track order status
- **Admin Dashboard** — Admins can manage products and orders
- **Image Uploads** — Product images handled via Multer

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| Framework | Express.js |
| Database | MongoDB + Mongoose |
| Authentication | JWT (AccessToken / RefreshToken) |
| File Uploads | Multer |

---

## 📁 Project Structure

```
E-commerce-platform-clothes/
│
├── src/
│   ├── modules/
│   │   ├── auth/
│   │   ├── product/
│   │   ├── cart/
│   │   ├── order/
│   │   └── admin/
│   ├── middlewares/
│   ├── utils/
│   └── app.js
│
├── uploads/
├── .env.example
├── package.json
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

- Node.js v18+
- MongoDB (local or Atlas)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/hazemmohamedd74/E-commerce-platform-clothes.git
cd E-commerce-platform-clothes

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env
# Fill in your values in .env

# 4. Start the server
npm start
```

The server will run at `http://localhost:3000`

---

## 🔐 Environment Variables

Create a `.env` file in the root directory based on `.env.example`:

```env
# Server
PORT=3000
NODE_ENV=development

# Database
MONGO_URI=mongodb://localhost:27017/ecommerce-clothes

# JWT
ACCESS_TOKEN_SECRET=your_access_token_secret
REFRESH_TOKEN_SECRET=your_refresh_token_secret
ACCESS_TOKEN_EXPIRES=15m
REFRESH_TOKEN_EXPIRES=7d

# File Upload
UPLOAD_PATH=uploads/
```

---

## 📡 API Endpoints

### 🔑 Auth
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login and receive tokens |
| POST | `/api/auth/refresh` | Refresh access token |
| POST | `/api/auth/logout` | Logout and invalidate token |

### 👕 Products
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products` | Get all products |
| GET | `/api/products/:id` | Get a single product |
| POST | `/api/products` | Create a product *(Admin only)* |
| PUT | `/api/products/:id` | Update a product *(Admin only)* |
| DELETE | `/api/products/:id` | Delete a product *(Admin only)* |

### 🛒 Cart
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/cart` | Get current user's cart |
| POST | `/api/cart` | Add item to cart |
| PUT | `/api/cart/:itemId` | Update item quantity |
| DELETE | `/api/cart/:itemId` | Remove item from cart |

### 📦 Orders
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/orders` | Place a new order |
| GET | `/api/orders` | Get current user's orders |
| GET | `/api/orders/:id` | Get order details |

### 🔧 Admin
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/admin/orders` | Get all orders |
| PUT | `/api/admin/orders/:id` | Update order status |

---

## 👤 Author

**Hazem Mohamed Abo Okil**
- GitHub: [@hazemmohamedd74](https://github.com/hazemmohamedd74)
- Email: Hazemmmohamedd74@gmail.com

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

