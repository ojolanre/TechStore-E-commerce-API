# Ecomejs - E-commerce REST API

A robust backend E-commerce REST API built with **Node.js**, **Express**, **Sequelize ORM**, and **MySQL**. It features complete user authentication and authorization (customer & admin roles), product and category management, shopping cart functionality, and order checkout processing.

🌐 **Live Web App**: [https://techstore-ecommerce-4gbb.onrender.com/index.html](https://techstore-ecommerce-4gbb.onrender.com/index.html)

---

## 🚀 Project Overview & Features

- **User Authentication & Authorization**: Secure registration and login using JWT (JSON Web Tokens) with role-based access control (`customer` and `admin`).
- **Product Management**: Public browsing of products with admin-only capabilities to create, update, and delete products.
- **Category Organization**: Categorize products with public retrieval and admin-only management.
- **Shopping Cart**: Add items and manage user-specific cart sessions.
- **Order Processing**: Seamless checkout system converting cart items into formal orders with order tracking.
- **Database ORM**: Uses Sequelize with `mysql2` supporting automatic table syncing and relational integrity.

---

## 🛠️ Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js (v5)
- **Database**: MySQL
- **ORM**: Sequelize (v6)
- **Authentication**: `jsonwebtoken`, `bcrypt`
- **Utilities**: `dotenv`, `cors`, `method-override`

---

## 📋 Prerequisites

- **Node.js** (v16 or higher recommended)
- **MySQL Server** (running locally or remotely, e.g., Aiven, Render, or XAMPP)
- **npm** or **yarn**

---

### Environment Variables (`.env.example`)

Create a `.env` file in the root directory with the following variables:

```env
PORT=5000
DB_NAME=your_database_name
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_DIALECT=mysql
DB_HOST=localhost
DB_PORT=3306
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRES_IN=1d
```

---

## ⚙️ Local Setup & Run Instructions

1. **Clone or open the project folder**:
   ```bash
   cd C:\Users\ojoco\Desktop\Ecomejs
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure environment variables**:
   Create your `.env` file in the root folder and fill in your MySQL database credentials and JWT secret.

4. **Run the application**:
   - For production:
     ```bash
     npm start
     ```
   - For development (with auto-restart via `nodemon`):
     ```bash
     npm run dev
     ```

The server will start on port `5000` (or your configured `PORT`), and Sequelize will automatically synchronize models with your MySQL database.

---

## 🔌 API Endpoints Summary

### 1. Authentication (`/api/auth`)
| Method | Endpoint | Description | Access |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Register a new user | Public |
| `POST` | `/api/auth/login` | Login and receive JWT token | Public |

### 2. Products (`/products`)
| Method | Endpoint | Description | Access |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Welcome message / API status | Public |
| `GET` | `/products` | Get all products | Public |
| `GET` | `/products/:id` | Get product by ID | Public |
| `POST` | `/products` | Add a new product | Admin Only |
| `PUT` | `/products/:id` | Update product details | Admin Only |
| `DELETE` | `/products/:id` | Delete a product | Admin Only |

### 3. Categories (`/categories`)
| Method | Endpoint | Description | Access |
| :--- | :--- | :--- | :--- |
| `GET` | `/categories` | Get all categories | Public |
| `GET` | `/categories/:id` | Get category products | Public |
| `POST` | `/categories` | Create a new category | Admin Only |
| `PUT` | `/categories/:id` | Update a category | Admin Only |
| `DELETE` | `/categories/:id` | Delete a category | Admin Only |

### 4. Cart (`/cart`)
| Method | Endpoint | Description | Access |
| :--- | :--- | :--- | :--- |
| `GET` | `/cart` | View user cart items | Authenticated |
| `POST` | `/cart/add` | Add item to cart | Authenticated |

### 5. Orders (`/orders`)
| Method | Endpoint | Description | Access |
| :--- | :--- | :--- | :--- |
| `POST` | `/orders/checkout` | Checkout cart and create order | Authenticated |

---

## 🗄️ Database Schema & Relationships

- **User**: Stores user credentials and roles (`customer` or `admin`).
- **Category**: Product categories.
- **Product**: Items belonging to a category (`categoryId` foreign key).
- **Cart & CartItem**: Active shopping cart linked to a user, holding product quantities.
- **Order & OrderItem**: Completed purchases capturing price at purchase, quantity, and order status (`pending`, `shipped`, `delivered`, `cancelled`).
