# Full-Stack Stock Trading Platform

![React](https://img.shields.io/badge/Frontend-React-61DAFB)
![Node.js](https://img.shields.io/badge/API-Node.js-339933)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248)

**One-line summary:** A full-stack stock-trading interface demo with account authentication, portfolio views, watchlists, and order management.

**Live demo:** [Open the live application](https://zerodha-frontend-taupe.vercel.app)

## Problem

This project demonstrates how a trading platform UI and API work together. It provides a public website, account signup and login, an authenticated dashboard, portfolio data, and order creation/removal.

This is a software demo inspired by Zerodha. It does **not** connect to a broker or execute real trades.

## Key Features

- Public landing, about, product, pricing, and support pages
- Username, email, and password signup
- Login, session verification, and logout
- Authenticated dashboard with a username summary
- Static watchlist data with a buy action and doughnut chart
- MongoDB-backed holdings and portfolio calculations
- Positions view backed by static dashboard data
- Funds overview UI
- Buy-order creation, order history, and order removal
- Separate landing, dashboard, and API applications

## Tech Stack

| Tool | Role |
| --- | --- |
| React 19 | Public website and authentication UI |
| React 18 | Trading dashboard UI |
| React Router | Client-side navigation in both React apps |
| Axios | Requests from the frontend apps to the Express API |
| Material UI | Dashboard icons and tooltips |
| Chart.js / react-chartjs-2 | Doughnut and vertical chart rendering |
| Node.js | JavaScript runtime for the backend |
| Express 5 | REST API and authentication routes |
| MongoDB / Mongoose | Storage and schemas for users and trading records |
| bcryptjs | Password hashing |
| JSON Web Token | Signed session tokens |
| cookie-parser / CORS | Cookie handling and cross-origin request control |
| Vercel | Landing and dashboard deployments |
| Render | Backend deployment |

## Architecture

The repository contains three independent applications:

```text
Browser
   |
   +--> frontend/  Public pages and authentication
   |
   +--> dashboard/ Authenticated trading dashboard
              |
              v
         backend/     Express API + MongoDB
```

After login, the landing app verifies the session and redirects to the dashboard. The dashboard verifies the session again and sends API requests with credentials and an optional bearer token.

### Folder Structure

```text
Full-Stack-Stock-Trading-Platform/
├── frontend/
│   ├── public/
│   └── src/
│       ├── landing_page/
│       │   ├── about/
│       │   ├── home/
│       │   ├── pricing/
│       │   ├── product/
│       │   ├── signup/
│       │   └── support/
│       ├── config.js
│       └── index.js
├── dashboard/
│   ├── public/
│   ├── build/       # Existing production build
│   └── src/
│       ├── components/
│       ├── data/
│       ├── config.js
│       └── index.js
├── backend/
│   ├── Controllers/
│   ├── Middleware/
│   ├── Routes/
│   ├── model/
│   ├── schemas/
│   ├── util/
│   └── index.js
└── README.md
```

## Database Models

MongoDB is accessed through Mongoose.

| Model | Fields |
| --- | --- |
| `User` | `email`, `username`, `password`, `createdAt` |
| `Holding` | `name`, `qty`, `avg`, `price`, `net`, `day` |
| `Position` | `product`, `name`, `qty`, `avg`, `price`, `net`, `day`, `isLoss` |
| `Order` | `userId`, `name`, `qty`, `price`, `mode`, `createdAt` |

The `Order.userId` field references the MongoDB user who created the order.

TODO: Confirm and document a data-seeding process for holdings and positions. The dashboard positions and part of the dashboard summary currently use static local data.

## API Routes

### Authentication

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/auth/signup` | Create a user and issue a session |
| `POST` | `/auth/login` | Authenticate a user and issue a session |
| `POST` | `/auth/verify` | Verify a cookie or bearer token |
| `POST` | `/auth/logout` | Clear the authentication cookie |

### Trading Data

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/allHoldings` | Return MongoDB holdings |
| `GET` | `/allPositions` | Return MongoDB positions |
| `GET` | `/orders` | Return orders for the authenticated user |
| `POST` | `/newOrder` | Create an order for the authenticated user |
| `DELETE` | `/orders/:id` | Remove an order owned by the authenticated user |

Holdings, positions, orders, and order creation/removal require authentication.

## Frontend Routes

| App | Routes |
| --- | --- |
| Landing app | `/`, `/signup`, `/login`, `/auth-home`, `/about`, `/product`, `/pricing`, `/support`, and `*` |
| Dashboard | `/`, `/orders`, `/holdings`, `/positions`, `/funds`, `/apps` |

## Authentication and Security

- Passwords are hashed with bcrypt before user documents are saved.
- User passwords require at least six characters.
- JWT session tokens expire after three days.
- The API accepts sessions through an HTTP-only `token` cookie or an `Authorization: Bearer <token>` header.
- Production cookies use `Secure` and `SameSite=None`; local development cookies use `SameSite=Lax`.
- Axios sends credentials and an interceptor can attach the dashboard bearer token.
- CORS allows configured origins plus the known deployed and localhost URLs.
- Order reads and deletes are restricted to the authenticated user's `userId`.

TODO: The repository does not include rate limiting, CSRF-specific protection, or automated security tests. The setup uses environment variables; no real secret values are included in this README.

## Setup

### Prerequisites

- Node.js
- npm
- A MongoDB database

### 1. Clone the Repository

```bash
git clone https://github.com/Ankit522coder/Full-Stack-Stock-Trading-Platform.git
cd Full-Stack-Stock-Trading-Platform
```

### 2. Configure the Backend

Create `backend/.env` and provide the variable names below:

```env
MONGO_URL=
TOKEN_KEY=
PORT=3002
FRONTEND_URL=http://localhost:3000
DASHBOARD_URL=http://localhost:3001
NODE_ENV=development
```

`PORT`, `FRONTEND_URL`, `DASHBOARD_URL`, and `NODE_ENV` are optional or environment-dependent. `MONGO_URL` and `TOKEN_KEY` are required by the backend.

Install and start:

```bash
cd backend
npm install
npm run dev
```

The API uses port `3002` by default.

### 3. Start the Landing App

Create `frontend/.env` only if the default local or deployed URLs need to be changed:

```env
REACT_APP_API_URL=http://localhost:3002
REACT_APP_DASHBOARD_URL=http://localhost:3001
REACT_APP_LANDING_URL=http://localhost:3000
```

Install and start:

```bash
cd frontend
npm install
npm start
```

The landing app uses port `3000` by default.

### 4. Start the Dashboard

Create `dashboard/.env` only if the default URLs need to be changed:

```env
REACT_APP_API_URL=http://localhost:3002
REACT_APP_LANDING_URL=http://localhost:3000
```

Install and start:

```bash
cd dashboard
npm install
npm start
```

The dashboard uses port `3001` by default.

Never commit real secret values or `.env` files.

## Screenshots

> Replace these placeholders with project screenshots.

### Landing Page

![Landing page screenshot placeholder](./screenshots/landing-page.png)

### Login and Signup

![Authentication screenshot placeholder](./screenshots/authentication.png)

### Dashboard

![Dashboard screenshot placeholder](./screenshots/dashboard.png)

### Orders

![Orders screenshot placeholder](./screenshots/orders.png)

## Challenges Solved

- Preserved authentication across separate frontend, dashboard, and backend origins.
- Added a bearer-token handoff fallback when cross-origin cookies are unavailable.
- Restricted order history and deletion to the authenticated user.
- Combined MongoDB-backed holdings and orders with static watchlist and position data.
- Split the public website and trading dashboard into independently runnable React applications.

## Future Scope

TODO: Confirm planned work with the project author. Before implementing new scope, verify it against the project goals.

- Live market-data integration
- Real-time holdings and positions
- Server-side order validation
- Automated tests for authentication and API ownership rules
- Data seeding and environment setup documentation

## Author

**Ankit Nain**

- [GitHub](https://github.com/Ankit522coder)
- LinkedIn: (https://www.linkedin.com/feed/foryou/)
- Email: (sagarnain18131421@gmail.com)
