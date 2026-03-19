# Riverside

Riverside is a full-stack MERN e-commerce web application for a succulent plant storefront. It includes product browsing, cart management, user authentication, checkout, order history, and PayPal payment integration, wrapped in a custom-branded React UI with parallax effects and themed visuals.

## Live Demo

https://riverside-t16c.onrender.com

## Tech Stack

- React
- React Router
- React Bootstrap
- Node.js
- Express
- MongoDB
- Mongoose
- JWT authentication
- PayPal API

## Features

- Browse products from a MongoDB-backed catalog
- View detailed product pages with pricing, ratings, and descriptions
- Add items to cart and manage quantities
- Sign up, sign in, and persist user sessions with JWT
- Save shipping address and payment method during checkout
- Create orders and view order history
- Pay for orders with PayPal
- Update user profile information
- Custom storefront styling with parallax scrolling and themed UI elements

## In Progress

- Admin dashboard
- Interactive delivery location selection
- Expanded payment support beyond the current PayPal checkout flow

## Project Structure

```text
frontend/   React client
backend/    Express API, MongoDB models, and routes
```

## Getting Started

### 1. Install dependencies

At the project root:

```bash
npm run build
```

Or install manually:

```bash
cd backend && npm install
cd ../frontend && npm install
```

### 2. Configure environment variables

Create a `.env` file inside `backend/` and add:

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PAYPAL_CLIENT_ID=your_paypal_client_id
```

### 3. Run the app

Start the backend:

```bash
cd backend
npm start
```

Start the frontend in a separate terminal:

```bash
cd frontend
npm start
```

## Screenshots

![Homepage screenshot 1](https://github.com/RC074/Riverside/assets/63427503/a1bcb507-a454-40d4-83a9-0d5dd51fa8c8)
![Homepage screenshot 2](https://github.com/RC074/Riverside/assets/63427503/8d7b9ab2-a342-41c9-9cd1-4d5bb51dbc40)
![Homepage screenshot 3](https://github.com/RC074/Riverside/assets/63427503/a120e868-2971-4a5b-a335-e7bc7b516fc8)
