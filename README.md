# False 9 Store

A full-stack, jersey-only football store built with the MERN stack. Customers can browse, filter and order jerseys without creating an account, and an admin manages products and orders from a protected panel.

**Live demo:** https://false9store.vercel.app

> Online payments use Razorpay test mode. No real money is charged.

## Contents
- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [How ordering works](#how-ordering-works)
- [Security](#security)
- [Data models](#data-models)
- [API reference](#api-reference)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Deployment](#deployment)
- [Future improvements](#future-improvements)

## Features

### Customer
- Home and Shop pages
- Filters for team, season, version, size and availability
- Product page with a swipeable photo gallery, thumbnails and discount badge
- Size-wise stock, with sold-out sizes disabled
- Cart that survives a page refresh
- Guest checkout with mobile number and pincode validation
- Cash on Delivery or Razorpay
- Order success, shipping and returns pages

### Admin
- Role-based, JWT-protected dashboard
- Add, edit and delete jerseys
- Photo uploads to Cloudinary using server-signed requests
- View orders and search by order number or phone
- Filter orders by status and move them through each stage

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, React Router 7, Vite 8, Axios, Context API, CSS |
| Backend | Node.js, Express 5 |
| Database | MongoDB with Mongoose |
| Authentication | JSON Web Tokens, bcryptjs |
| Payments | Razorpay |
| Image storage | Cloudinary |
| Hosting | Vercel (frontend) |

## Architecture

```mermaid
flowchart LR
  U[Browser: React app] -->|REST / JSON| A[Express API]
  A --> D[(MongoDB)]
  A -->|Create payment order| R[Razorpay]
  A -->|Sign upload| U
  U -->|Signed photo upload| C[Cloudinary]
```

## How ordering works
1. The server validates the cart, customer details and address.
2. Prices and stock are read from the database, so prices sent by the browser are never trusted.
3. Stock is reduced with a conditional update, which prevents overselling.
4. The order is saved. For online payment, a Razorpay order is created for the server-calculated total.
5. The payment signature is verified on the server using HMAC SHA-256.
6. If order creation fails or the customer closes the payment window, the stock is restored.

Order status flow:

```
placed -> confirmed -> shipped -> delivered
placed / confirmed -> cancelled (stock is restored)
```

A flat delivery charge of ₹10 is used for this demo.

## Security
- Passwords are hashed with bcrypt before saving
- Login tokens expire after 7 days
- Admin routes check both the token and the user's role
- CORS allows browser requests only from the configured frontend addresses
- Razorpay and Cloudinary secrets stay on the server

## Data models

| Model | Main fields |
| --- | --- |
| Jersey | name, team, season, version, price, salePrice, sizes (size and stock), images, description, isFeatured |
| Order | orderNumber, items, customer, address, paymentMethod, paymentStatus, orderStatus, itemsTotal, shippingFee, total |
| User | name, email, password (hashed), role |

Versions: fan, player, retro, kids, embroidered and printed.

## API reference

All routes start with `/api`.

| Method | Route | Access | Purpose |
| --- | --- | --- | --- |
| POST | `/auth/register` | Public | Create a user |
| POST | `/auth/login` | Public | Log in |
| GET | `/auth/me` | Logged in | Current user |
| GET | `/jerseys` | Public | List, filter, sort and paginate |
| GET | `/jerseys/filters` | Public | Available teams and seasons |
| GET | `/jerseys/:id` | Public | One jersey |
| POST | `/jerseys` | Admin | Add a jersey |
| PUT | `/jerseys/:id` | Admin | Update a jersey |
| DELETE | `/jerseys/:id` | Admin | Delete a jersey |
| POST | `/orders` | Public | Place an order |
| POST | `/orders/verify` | Public | Verify a payment |
| POST | `/orders/cancel` | Public | Cancel an unpaid online order |
| GET | `/orders` | Admin | List and search orders |
| GET | `/orders/:id` | Admin | One order |
| PUT | `/orders/:id/status` | Admin | Change order status |
| GET | `/uploads/signature` | Admin | Sign a photo upload |

## Project structure

```
client/
  src/
    api/          Axios setup and Cloudinary upload
    components/   Reusable UI and admin route guard
    context/      Authentication and cart state
    pages/        Store and admin pages
server/
  config/         Database connection and team list
  middleware/     Authentication and admin checks
  models/         Jersey, Order and User
  routes/         Auth, jerseys, orders and uploads
  server.js       Application entry point
```

## Getting started

### Requirements
Node.js 20.19+ or 22.12+, a MongoDB database, and Razorpay (test) and Cloudinary accounts.

### 1. Clone
```bash
git clone https://github.com/kaif2518/false9store.git
cd false9store
```

### 2. Environment variables

`server/.env`
```
MONGO_URI=
JWT_SECRET=
CLIENT_URL=http://localhost:5173
PORT=5000
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

`client/.env`
```
VITE_API_URL=http://localhost:5000/api
```

### 3. Run
```bash
cd server
npm install
npm run dev
```

In a second terminal:
```bash
cd client
npm install
npm run dev
```

### 4. Create an admin
Register a user through `POST /api/auth/register`, then change that user's `role` to `admin` in MongoDB.

## Deployment
The frontend is hosted on Vercel, with a rewrite rule so that page refreshes work. Set `VITE_API_URL` to the deployed API, and set `CLIENT_URL` on the server to the frontend address.

## Future improvements
- Razorpay webhooks for payments interrupted in the browser
- Rate limiting on login and order routes
- Automated tests

## Author
**Mohammed Kaif** | [GitHub](https://github.com/kaif2518)
