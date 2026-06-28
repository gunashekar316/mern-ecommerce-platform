# E-Commerce Frontend (React + Vite)

This directory contains the user interface for the E-Commerce platform. It is built for speed and developer experience using **Vite** and **React 18**.

## 🛠 Tech Stack
- **Framework**: React 18
- **Build Tool**: Vite
- **State Management**: Redux Toolkit & React-Redux
- **Styling**: Tailwind CSS & Flowbite
- **Routing**: React Router v6
- **Integrations**: PayPal JS SDK, ApexCharts

## 🏗 Architecture & Best Practices
- **Redux Slices**: Application state is divided into logical slices (e.g., `cartSlice`, `authSlice`) using Redux Toolkit for minimal boilerplate.
- **Component Design**: UI elements are heavily modularized, leveraging Tailwind utility classes to avoid global CSS conflicts.
- **Protected Routes**: React Router is used to implement authentication guards, ensuring only authenticated users access checkout, and only administrators access the analytics dashboard.
