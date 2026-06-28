# E-Commerce REST API (Node.js + Express)

This directory contains the backend service that powers the E-Commerce platform. It follows a traditional MVC (Model-View-Controller) architectural pattern.

## 🛠 Tech Stack
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ORM
- **Security**: JWT (JSON Web Tokens), Bcrypt.js, CORS
- **File Uploads**: Multer

## 🏗 Architecture & Security
- **Controllers & Routes**: Business logic is strictly decoupled from route definitions to maintain clean, testable code.
- **Middleware Authorization**: Custom middleware functions verify JWT signatures to protect sensitive endpoints (`/api/orders`, `/api/users`).
- **Data Validation**: Mongoose schemas enforce strict data typing and relationship constraints (e.g., tying Orders to User IDs and Product IDs).
- **Error Handling**: Uses `express-async-handler` to seamlessly catch promise rejections and pass them to a global error-handling middleware.
