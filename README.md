<div align="center">
  <h1>Full-Stack E-Commerce Platform</h1>
  <p>
    <strong>A robust, scalable E-Commerce solution built with the MERN Stack.</strong>
  </p>
  <p>
    <img src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
    <img src="https://img.shields.io/badge/Express.js-404D59?style=for-the-badge" alt="Express.js" />
    <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
    <img src="https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
    <img src="https://img.shields.io/badge/Redux-593D88?style=for-the-badge&logo=redux&logoColor=white" alt="Redux" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind" />
  </p>
</div>

## 📖 About the Project

This project is a comprehensive, production-ready E-Commerce application. It features a fully functional shopping cart, secure user authentication, order management, and a robust administrative dashboard for data visualization. 

The application is built using the **MERN stack** (MongoDB, Express, React, Node.js) with a strong emphasis on clean architecture, secure payment integration, and global state management.

## 🚀 Key Features

- **Global State Management**: Utilizes Redux Toolkit for predictable, centralized state container handling shopping carts and user sessions.
- **Secure Authentication**: Implements JSON Web Tokens (JWT) and Bcrypt for robust password hashing and protected API routes.
- **Payment Processing**: Integrated with the **PayPal REST API** for handling secure checkout flows.
- **Admin Dashboard**: Features real-time sales and product analytics powered by **ApexCharts**.
- **Modern UI**: Styled with **Tailwind CSS** and Flowbite for a highly responsive, accessible user interface.

## 📂 Project Structure

This repository is organized as a mono-repo containing both the client and server codebases:

```text
mern-e-commerce-store/
├── frontend/         # React SPA (Vite, Redux, Tailwind)
│   ├── src/          # Components, Redux slices, and pages
│   └── README.md     # Frontend documentation
│
├── backend/          # Node.js / Express API
│   ├── controllers/  # Route logic and business rules
│   ├── models/       # Mongoose schemas
│   ├── routes/       # API endpoints
│   └── README.md     # Backend API documentation
```

## ⚙️ Getting Started

To run this project locally, you will need to set up both the frontend and backend environments concurrently.

### Prerequisites
- Node.js (v18+ recommended)
- MongoDB (Local instance or MongoDB Atlas)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd mern-e-commerce-store
   ```

2. **Install dependencies**
   Install root dependencies, then frontend and backend dependencies.
   ```bash
   npm install
   cd frontend && npm install
   cd ../backend && npm install
   ```

3. **Environment Variables**
   - Create a `.env` file in the root based on `example-env.env` and fill in your MongoDB URI, JWT Secret, and PayPal configuration.

4. **Run the Application**
   ```bash
   npm run dev
   ```
   *This command boots both the React development server and the Node.js API simultaneously.*
