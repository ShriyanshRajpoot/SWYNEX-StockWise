# StockWise – Smart Inventory Management System

## 1. Project Overview

StockWise is a full-stack inventory management web application developed using the MERN stack (MongoDB, Express.js, React.js, and Node.js).

It is designed to help small and medium-sized businesses manage products, monitor stock levels, maintain supplier information, and track inventory movements efficiently.

## 2. Problem Statement

Many businesses still manage inventory using spreadsheets or manual registers. This can lead to inaccurate stock records, difficulty tracking products, and delays in identifying low-stock items.

StockWise aims to provide a centralized platform to simplify and organize inventory management.

## 3. Project Objectives

- Simplify product and inventory management.
- Maintain accurate stock quantities.
- Track stock-in and stock-out operations.
- Manage suppliers and product categories.
- Identify products with low stock levels.
- Provide inventory statistics and reports.
- Implement secure authentication and role-based access.

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend user interface |
| Vite | Frontend development and build tool |
| Tailwind CSS | UI styling |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| Mongoose | MongoDB object modeling |
| JWT | Authentication |
| bcrypt | Password hashing |
| Git & GitHub | Version control |

## 5. Main Features

### Authentication
- User registration and login.
- Secure password hashing.
- JWT-based authentication.
- Admin and Staff roles.

### Product Management
- Add new products.
- View all products.
- Update product information.
- Delete products.
- Search and filter products.

### Category Management
- Create and manage categories.
- Organize products by category.

### Supplier Management
- Add supplier information.
- Update supplier details.
- View supplier records.

### Inventory Management
- Record stock-in operations.
- Record stock-out operations.
- Automatically update stock quantities.
- Maintain stock movement history.
- Prevent negative stock quantities.

### Low Stock Alerts
- Configure minimum stock levels.
- Identify products below their threshold.
- Display low-stock notifications.

### Dashboard and Analytics
- Total products.
- Available stock.
- Low-stock product count.
- Inventory value.
- Stock movement summaries.
- Visual reports.

### Advanced Features
- Purchase and sales records.
- CSV report exports.
- Inventory activity history.

## 6. System Architecture

StockWise follows a three-tier client-server architecture.

### Frontend Layer
Built using React.js and Tailwind CSS.

Responsibilities:
- Display application pages and components.
- Handle user interactions.
- Validate forms.
- Send HTTP requests to backend APIs.
- Display inventory data and analytics.

### Backend Layer
Built using Node.js and Express.js.

Responsibilities:
- Handle API requests.
- Authenticate and authorize users.
- Validate incoming data.
- Execute inventory business logic.
- Communicate with MongoDB.
- Return JSON responses.

### Database Layer
MongoDB stores application data.

Responsibilities:
- Store user information.
- Maintain product records.
- Store categories and supplier details.
- Record purchases, sales, and stock movements.

### Application Flow

React Frontend → Express REST API → Backend Controllers and Services → Mongoose Models → MongoDB

## 7. Database Design

The application will initially use the following MongoDB collections.

### Users Collection

| Field | Type |
|---|---|
| name | String |
| email | String |
| passwordHash | String |
| role | String |
| createdAt | Date |

### Products Collection

| Field | Type |
|---|---|
| name | String |
| sku | String |
| description | String |
| category | ObjectId |
| supplier | ObjectId |
| quantity | Number |
| price | Number |
| costPrice | Number |
| minStockLevel | Number |
| createdAt | Date |

### Categories Collection

| Field | Type |
|---|---|
| name | String |
| description | String |
| createdAt | Date |

### Suppliers Collection

| Field | Type |
|---|---|
| name | String |
| email | String |
| phone | String |
| address | String |
| createdAt | Date |

### StockMovements Collection

| Field | Type |
|---|---|
| product | ObjectId |
| type | String |
| quantity | Number |
| previousQuantity | Number |
| newQuantity | Number |
| performedBy | ObjectId |
| note | String |
| createdAt | Date |

### Purchases Collection

| Field | Type |
|---|---|
| supplier | ObjectId |
| items | Array |
| totalAmount | Number |
| status | String |
| createdBy | ObjectId |
| createdAt | Date |

### Sales Collection

| Field | Type |
|---|---|
| items | Array |
| totalAmount | Number |
| createdBy | ObjectId |
| createdAt | Date |

## 8. REST API Endpoints

### Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/auth/register | Register user |
| POST | /api/auth/login | User login |
| GET | /api/auth/me | Get logged-in user |

### Product APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/products | Get all products |
| POST | /api/products | Create product |
| GET | /api/products/:id | Get a product |
| PUT | /api/products/:id | Update product |
| DELETE | /api/products/:id | Delete product |

### Category APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/categories | Get categories |
| POST | /api/categories | Create category |
| PUT | /api/categories/:id | Update category |
| DELETE | /api/categories/:id | Delete category |

### Supplier APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/suppliers | Get suppliers |
| POST | /api/suppliers | Create supplier |
| PUT | /api/suppliers/:id | Update supplier |
| DELETE | /api/suppliers/:id | Delete supplier |

### Inventory APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/stock/movements | Get stock history |
| POST | /api/stock/in | Record stock-in |
| POST | /api/stock/out | Record stock-out |
| POST | /api/stock/adjustments | Adjust stock |
| GET | /api/stock/low-stock | Get low-stock products |

### Purchase and Sales APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/purchases | Get purchases |
| POST | /api/purchases | Create purchase |
| GET | /api/sales | Get sales |
| POST | /api/sales | Create sale |

### Dashboard and Reports APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/dashboard/summary | Dashboard statistics |
| GET | /api/reports/inventory | Inventory report |
| GET | /api/reports/sales | Sales report |

## 9. Frontend Screens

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

## 10. Project Folder Structure

```text
SWENYX-StockWise/
│
├── client/
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── layouts/
│       ├── pages/
│       ├── services/
│       ├── hooks/
│       ├── utils/
│       ├── App.jsx
│       └── main.jsx
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   └── server.js
│
├── .gitignore
└── README.md
```

## 11. Security Considerations

- Hash passwords using bcrypt.
- Use JWT for authentication.
- Protect private API routes.
- Implement role-based access control.
- Validate incoming data.
- Store sensitive configuration in environment variables.
- Never expose database credentials or JWT secrets.

## 12. Expected Outcome

StockWise will provide a centralized inventory management platform that helps businesses maintain accurate product records, monitor stock levels, manage suppliers, track inventory movements, and generate inventory reports.

The application will be designed with a modular architecture to make it maintainable and scalable.

## 13. Future Enhancements

- Barcode scanning.
- Multiple warehouse management.
- Automated email notifications.
- Inventory forecasting.
- Advanced business analytics.

---

**Project Name:** StockWise – Smart Inventory Management System

**Project Type:** Full-Stack Web Application

**Technology:** MERN Stack

**Repository:** SWENYX-StockWise