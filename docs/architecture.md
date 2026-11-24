# StockWise – System Architecture

## 1. Project Overview

**StockWise** is a Smart Inventory Management System designed to help small and medium-sized businesses manage their inventory efficiently.

It provides a centralized platform to manage products, categories, suppliers, stock movements, purchases, and sales.

## 2. Problem Statement

Many small businesses manage inventory manually using notebooks or spreadsheets. This can lead to incorrect stock records, difficulty tracking products, and delays in identifying low-stock items.

StockWise aims to simplify inventory management through a centralized web application.

## 3. Objectives

- Manage products and categories.
- Track stock-in and stock-out operations.
- Maintain inventory movement history.
- Manage suppliers.
- Identify low-stock products.
- Display inventory statistics through a dashboard.
- Generate inventory and sales reports.

## 4. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js, Vite, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt |
| Charts | Recharts |
| Version Control | Git and GitHub |

## 5. Main Features

### Core Features
- User registration and login.
- Product management (CRUD).
- Category management.
- Supplier management.
- Stock-in and stock-out management.
- Stock movement history.
- Low-stock alerts.
- Dashboard with inventory statistics.

### Selected Advanced Features
- Admin and Staff roles.
- Purchase and sales records.
- Inventory analytics.
- CSV report export.

## 6. Database Models

### User
- name
- email
- password
- role

### Product
- name
- description
- sku
- category
- supplier
- quantity
- price
- reorderLevel

### Category
- name
- description

### Supplier
- name
- email
- phone
- address

### StockMovement
- product
- movementType (IN, OUT, ADJUSTMENT)
- quantity
- note
- createdBy
- createdAt

### Purchase
- supplier
- products
- totalAmount
- purchaseDate

### Sale
- products
- totalAmount
- saleDate
- createdBy

## 7. API Routes

### Authentication
- POST `/api/auth/register`
- POST `/api/auth/login`
- GET `/api/auth/me`

### Products
- GET `/api/products`
- POST `/api/products`
- GET `/api/products/:id`
- PUT `/api/products/:id`
- DELETE `/api/products/:id`

### Categories
- GET `/api/categories`
- POST `/api/categories`
- PUT `/api/categories/:id`
- DELETE `/api/categories/:id`

### Suppliers
- GET `/api/suppliers`
- POST `/api/suppliers`
- PUT `/api/suppliers/:id`
- DELETE `/api/suppliers/:id`

### Inventory
- GET `/api/stock/movements`
- POST `/api/stock/in`
- POST `/api/stock/out`
- POST `/api/stock/adjustments`
- GET `/api/stock/low-stock`

### Purchases and Sales
- GET/POST `/api/purchases`
- GET/POST `/api/sales`

### Dashboard and Reports
- GET `/api/dashboard/summary`
- GET `/api/reports/inventory`
- GET `/api/reports/sales`

## 8. Frontend Screens

1. Login Page
2. Registration Page
3. Dashboard
4. Products Page
5. Add/Edit Product Page
6. Categories Page
7. Suppliers Page
8. Inventory Management Page
9. Stock History Page
10. Purchases Page
11. Sales Page
12. Reports Page
13. User Profile Page

## 9. System Architecture

The application follows a three-layer architecture:

**Frontend Layer:** React provides the user interface and communicates with the backend using HTTP requests.

**Backend Layer:** Express.js handles API requests, authentication, validation, business logic, and authorization.

**Database Layer:** MongoDB stores users, products, categories, suppliers, and inventory transactions. Mongoose manages database models and queries.

### Request Flow

React Frontend → Express REST API → Middleware/Controllers → Mongoose → MongoDB

The response is returned to the frontend in JSON format.

## 10. Security

- Passwords will be hashed using bcrypt.
- JWT will be used for authentication.
- Protected routes will restrict unauthorized access.
- Role-based authorization will distinguish Admin and Staff permissions.
- Input validation will be applied to API requests.
- Sensitive configuration will be stored in environment variables.
- The `.env` file will not be committed to GitHub.

## 11. Expected Outcome

StockWise is planned as a responsive inventory management application that helps businesses maintain accurate stock records, monitor inventory levels, and understand their inventory activity.

## 12. Future Enhancements

- Barcode scanning.
- Email notifications for low stock.
- Advanced sales analytics.
- Multi-store inventory management.

---

**Project Status:** Architecture planning and starter repository.

*Note: The features, APIs, and database models described above are planned. They have not yet been implemented.*