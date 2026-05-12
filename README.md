# Express Sequelize CRUD API

## Project Description

This is a simple backend application built using Node.js, Express, Sequelize, Sequelize CLI, and MySQL.

The project demonstrates:

- Creating models using Sequelize
- Defining relationships between models
- Using Sequelize migrations
- Building RESTful CRUD APIs
- Organizing routes and controllers

The project contains two models:

- User
- Order

The relationship between them is one-to-many:

- One User can have many Orders
- Each Order belongs to one User

---

## Technologies Used

- Node.js
- Express.js
- Sequelize
- Sequelize CLI
- MySQL
- mysql2
- Nodemon

---

## Project Structure

```txt
express-sequelize-crud/
│
├── config/
├── controllers/
│   ├── userController.js
│   └── orderController.js
│
├── migrations/
├── models/
│   ├── user.js
│   └── order.js
│
├── routes/
│   ├── userRoutes.js
│   └── orderRoutes.js
│
├── server.js
├── package.json
└── README.md