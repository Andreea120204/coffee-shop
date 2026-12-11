# ☕ Coffee Shop

An online store for coffee accessories, built with **Angular 19** and a lightweight **Node.js + Express** REST API.

Users can browse and search products, read and write reviews, manage a shopping cart and place an order. Authenticated users get access to an admin panel.

## Features

- **Product catalogue** with real-time search
- **Product details** with image, price, reviews and a form to add a new review
- **Shopping cart** persisted in `localStorage`, with automatic subtotal, shipping and total calculation
- **Checkout** with a reactive form for delivery details and payment method
- **Authentication** with a route guard and an HTTP interceptor that attaches the token to API requests
- **Admin panel** with statistics and review management (authenticated delete)
- **Lazy-loaded routes** and a custom 404 page

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | Angular 19 (standalone components, Signals, `@if` / `@for` control flow), TypeScript, RxJS, Reactive & template-driven forms |
| Backend | Node.js, Express (REST API: `GET`, `POST`, `DELETE`) |
| Storage | JSON file for products and reviews, `localStorage` for session and cart |

## Project Structure

```
coffee-shop/
├── frontend/   # Angular 19 application
└── api/        # Node.js + Express REST API
```

## Getting Started

**Requirements:** Node.js 20+ and npm 10+

Run the API and the frontend in two separate terminals:

```bash
# Terminal 1 – API (http://localhost:8055)
cd api
npm install
npm start
```

```bash
# Terminal 2 – Frontend (http://localhost:4200)
cd frontend
npm install
npm start
```

Then open [http://localhost:4200](http://localhost:4200) in your browser.
