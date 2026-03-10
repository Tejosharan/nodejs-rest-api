# RESTful API — Node.js + Express + MongoDB

A production-ready REST API with JWT authentication, role-based access control, rate limiting, and full CRUD operations for products and orders.

## Features
- JWT Authentication (register, login, protected routes)
- Role-based access control (user / admin)
- Products API with search, filter, pagination
- Orders API with stock management
- Rate limiting (100 req / 15 min)
- Input validation & error handling
- Soft delete for products

## Tech Stack
- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB + Mongoose
- **Auth:** JWT, bcryptjs
- **Security:** express-rate-limit, CORS

## Getting Started
```bash
npm install
# Create .env:
# MONGO_URI=mongodb://localhost:27017/rest-api-demo
# JWT_SECRET=your_secret_key
npm run dev
```

## API Reference

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Register new user |
| POST | /api/auth/login | Login & get token |
| GET | /api/auth/me | Get current user |

### Products
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | /api/products | Public | List products (filter, search, paginate) |
| GET | /api/products/:id | Public | Get single product |
| POST | /api/products | Admin | Create product |
| PUT | /api/products/:id | Admin | Update product |
| DELETE | /api/products/:id | Admin | Deactivate product |

### Orders
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /api/orders | User | Place order |
| GET | /api/orders/my | User | My orders |
| GET | /api/orders/:id | User/Admin | Order detail |
| PUT | /api/orders/:id/status | Admin | Update status |
| GET | /api/orders | Admin | All orders |

### Query Params for GET /api/products
- `category` — filter by category
- `search` — full-text search
- `minPrice`, `maxPrice` — price range
- `page`, `limit` — pagination
- `sort` — sort field (e.g. `-price`)
