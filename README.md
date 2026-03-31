# Bid-a-car Backend API

Backend API for a car bidding and marketplace platform.

## Tech Stack

- Node.js + Express
- PostgreSQL + Sequelize
- JWT authentication
- Cloudinary (media uploads)
- Nodemailer (email notifications)

## Features

- User authentication and profile management
- Car listings, local offers, and dealer modules
- Bidding and bid-car workflows
- Funds, saved cars, parts requests, and loan applications
- Admin APIs for auth, users, bids, orders, invoices, and notifications

## Project Structure

```text
src/
  controllers/
  services/
  repositories/
  routes/
    admin/
  db/
    models/
    migrations/
```

## Getting Started

### 1) Install dependencies

```bash
npm install
```

### 2) Configure environment

Create a `.env` file in the project root and set at least:

```env
PORT=3000
NODE_ENV=development

DB_USERNAME=
DB_PASSWORD=
DB_NAME=
DB_HOST=
DB_PORT=5432

TOKEN_SECRET=
TOKEN_EXPIRY=7d

FRONTEND_URL=
FRONTEND_URL_ADMIN=
FRONTEND_URL_LOCAL=

SMTP_HOST=
SMTP_PORT=
SMTP_SERVICE=
SMTP_MAIL=
SMTP_PASSWORD=

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

BASE_URL=
API_KEY=
CLEARVIN_BASE_URL=
CLEARVIN_BEARER_TOKEN=
```

### 3) Run database migrations

```bash
npm run migrate
```

### 4) Start the server

```bash
npm run dev
```

Server runs on `http://localhost:3000` by default.

## API Base Paths

- `/api/v1` for public/authenticated routes
- `/api/v1/admin` for admin routes

Main route groups include:

- `auth`, `user`, `cars`, `localCars`, `carDealer`, `reviews`
- `clearvin`, `bidCars`, `bids`, `funds`, `savedCars`
- `partsRequest`, `loanApplications`
- Admin: `adminAuth`, `adminUser`, `adminBid`, `adminOrder`, `invoice`, `notificationEmail`, `adminLoanApplication`, `adminPartsRequest`

## Scripts

- `npm run dev` - Start development server with Nodemon
- `npm run migrate` - Run Sequelize migrations
- `npm start` - Runs `prestart` then starts server

