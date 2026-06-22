# E-Commerce Backend Application

A scalable and secure E-Commerce Backend built with Node.js, Express.js, Sequelize ORM, and MySQL. This project provides RESTful APIs for managing users, products, categories, carts, and orders while implementing JWT-based authentication and authorization.

## 🚀 Features

* User Registration & Login
* JWT Authentication & Authorization
* Password Hashing with Bcrypt
* Product Management (CRUD)
* Category Management (CRUD)
* Cart Functionality
* Order Processing
* Relational Database Mapping using Sequelize
* RESTful API Architecture
* Error Handling & Validation
* Scalable Layered Project Structure

## 🛠️ Tech Stack

* Node.js
* Express.js
* Sequelize ORM
* MySQL
* JWT (JSON Web Token)
* Bcrypt
* JavaScript (ES6+)

## 📂 Project Structure

```
project-root/
│
├── controller/
├── models/
├── routes/
├── middleware/
├── config/
├── database/
├── utils/
├── app.js
└── package.json
```

## 🔑 Authentication Flow

1. User registers with email and password.
2. Password is hashed using Bcrypt before storing.
3. User logs in with valid credentials.
4. JWT token is generated and returned.
5. Protected routes verify the token before granting access.

## 📦 API Modules

### User APIs

* Register User
* Login User
* Get User Profile

### Category APIs

* Create Category
* Update Category
* Delete Category
* Get Categories

### Product APIs

* Create Product
* Update Product
* Delete Product
* Get Products

### Cart APIs

* Add to Cart
* Update Cart Quantity
* Remove from Cart
* View Cart

### Order APIs

* Place Order
* View Orders
* Order Details

## ⚙️ Installation

1. Clone the repository

```bash
git clone <repository-url>
```

2. Navigate to the project directory

```bash
cd project-name
```

3. Install dependencies

```bash
npm install
```

4. Configure environment variables

Create a `.env` file:

```env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=ecommerce_db
JWT_SECRET=your_secret_key
```

5. Start the server

```bash
npm start
```

## 🎯 Learning Outcomes

This project demonstrates:

* REST API Development
* Authentication & Authorization
* Database Relationships
* Sequelize Associations
* Backend Architecture
* Secure Password Management
* Real-world E-Commerce Backend Design

## 👨‍💻 Author

Rajnish Singh Chouhan

If you found this project useful, feel free to star the repository.
