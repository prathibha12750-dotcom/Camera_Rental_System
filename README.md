# Southern Camera Rental (SCR)

**Camera Equipment Rental and Photographer Booking System**

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black) ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white) ![Express](https://img.shields.io/badge/Express-5-000000?logo=express) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

A full-stack web application developed to streamline camera equipment rentals and photographer bookings for Southern Camera Rental. The system brings equipment availability, booking requests, rental operations, billing, security deposits and administrative management into a single platform.

Developed as a group academic project for **CSS3223 – Software Development Project**, BSc (Hons) in Computer Science, University of Ruhuna, Sri Lanka.

## Table of Contents

- [Features](#features)
- [Core Workflows](#core-workflows)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Overview](#api-overview)
- [Security and Data Integrity](#security-and-data-integrity)
- [Testing](#testing)
- [Project Scope](#project-scope)

## Features

### Customer (`CUSTOMER`)

- Register, sign in and manage a personal profile.
- Browse equipment, view rental prices and check date availability.
- Submit rental requests and track rental history and status.
- Discover photographers by specialization, location and hourly rate.
- View photographer profiles, packages, portfolios and availability.
- Request photographer bookings and manage existing bookings.
- Apply to become a photographer.
- View billing information, invoices, payment history and notifications.

### Photographer (`PHOTOGRAPHER`)

- Manage professional profile, pricing, packages and portfolio.
- Maintain availability and manage customer booking requests.
- View notifications and booking history.
- View subscription status, submit subscription payment receipts and track payment history.
- Complete mandatory password changes when required.

### Clerk (`CLERK`)

- Review rental requests, issue equipment and record returns.
- Verify rental payments and subscription payment receipts.
- Record equipment damage and manage maintenance-related operations.
- Review overdue penalties and damage deductions.
- Generate rental agreements and verify signed handover and return documents.
- Process security deposit settlements and record refund payouts.

### Administrator (`STAFF_ADMIN`)

- Manage customers, photographers and clerks.
- Review photographer applications and manage subscriptions.
- Manage equipment inventory and categories.
- Oversee rental operations, invoices, payments, deposits and refunds.
- Access reports, activity logs and notifications.

### Shared and Public Features

- Role-specific dashboards and protected navigation.
- Public homepage, About Us and Contact Us pages.
- Email communication and in-app notifications.
- Scheduled rental return reminders, overdue reminders and subscription processing.

## Core Workflows

### Equipment Rental

```mermaid
flowchart LR
    A[PENDING] --> B[CONFIRMED]
    A --> F[REJECTED]
    B --> C[ACTIVE]
    C --> D[RETURNED]
    D --> E[COMPLETED]
```

Customers request equipment for selected dates. Staff review availability, approve or reject requests, verify applicable payments and complete handover procedures before issuing equipment. On return, staff record equipment condition, review applicable penalties or damage charges and settle the security deposit. Eligible requests may also be cancelled.

### Rental Agreement and Deposit Settlement

The system supports a two-page rental agreement PDF containing handover and return acknowledgement sections. Staff record equipment condition and accessories, generate the agreement, upload signed documents and verify them at the relevant stages.

Deposit settlement supports full refunds, partial refunds and full deductions. The refund workflow separates preparation, pending refund creation and payout confirmation. The application records financial transactions; it does not automatically transfer money to a customer's bank account.

### Photographer Booking

Customers browse photographer profiles and availability and submit booking requests. Photographers manage incoming requests and update booking status. Subscription management and payment receipt verification support photographer account access.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite 8, Tailwind CSS 4, React Router, Axios, Lucide React |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Tokens (JWT), bcryptjs |
| API security | Helmet, CORS, express-rate-limit |
| File handling | Multer |
| PDF generation | PDFKit, jsPDF |
| Email | Nodemailer with Gmail SMTP |
| Background scheduling | node-cron |
| Development and testing | Nodemon, ESLint, Cypress, Postman |
| Version control | Git and GitHub |

## System Architecture

```mermaid
flowchart TD
    U[Customer / Photographer / Clerk / Administrator] --> UI[React Web Application]
    UI -->|HTTP REST API / JWT| API[Node.js and Express]
    API --> M[Authentication and Authorization Middleware]
    M --> C[Controllers and Services]
    C -->|Mongoose| DB[(MongoDB)]
    C --> PDF[PDF Generation]
    C --> MAIL[Gmail SMTP]
    S[Background Schedulers] --> C
```

The application separates the presentation layer from the REST API and persistence layer. Express routes delegate business operations to controllers and services, while Mongoose models define database structures. Background schedulers handle time-dependent rental and subscription operations.

## Project Structure

```text
Camera_Rental_System/
├── client/
│   ├── public/              # Branding and static assets
│   ├── src/
│   │   ├── pages/           # Public and role-specific pages
│   │   ├── routes/          # Navigation and route protection
│   │   ├── services/        # API communication
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── cypress/             # Frontend smoke test
│   ├── .env.example
│   ├── package.json
│   └── vite.config.js
├── server/
│   ├── src/
│   │   ├── config/          # Database and application configuration
│   │   ├── controllers/     # Business operations
│   │   ├── middleware/      # Authentication, authorization and uploads
│   │   ├── models/          # Mongoose schemas
│   │   ├── routes/          # REST API endpoints
│   │   ├── seed/            # Administrator initialization
│   │   ├── services/        # Business services and schedulers
│   │   ├── utils/           # Shared utilities
│   │   ├── app.js
│   │   └── server.js
│   ├── package.json
│   └── test*.js             # Standalone development checks
└── README.md
```

## Getting Started

### 1. Prerequisites

- Node.js 22.13+ (a supported newer LTS release is recommended) and npm
- Git
- MongoDB Atlas or a local MongoDB instance
- Gmail account with an app password, if email functionality is required

### 2. Clone the repository

```bash
git clone https://github.com/prathibha12750-dotcom/Camera_Rental_System.git
cd Camera_Rental_System
```

### 3. Install dependencies

From the repository root:

```bash
cd server
npm ci
cd ../client
npm ci
cd ..
```

### 4. Configure the backend

Create `server/.env` with the following variables. Replace the example values with your own configuration.

```dotenv
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/scr_dev
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=1d
CLIENT_URL=http://localhost:5174

EMAIL_USER=
EMAIL_APP_PASSWORD=
CONTACT_RECEIVER_EMAIL=

BANK_NAME=
BANK_ACCOUNT_NAME=
BANK_ACCOUNT_NUMBER=
BANK_BRANCH=
```

For MongoDB Atlas, replace `MONGODB_URI` with your Atlas connection string and configure database-user permissions and network access. Email credentials are needed for email-dependent features. Bank details must be configured to display bank transfer instructions. Use fictional bank details and a separate database for demonstrations and testing.

**Never commit `.env` files, credentials, real payment receipts or signed customer documents.**

### 5. Configure the frontend

Create `client/.env` using `client/.env.example` as a reference:

```dotenv
VITE_API_URL=/api
```

The Vite development server proxies `/api` requests to `http://localhost:5000`. For a separately hosted API, set `VITE_API_URL` to its full API base URL (including `/api`) and configure the backend CORS origin accordingly.

### 6. Initialize the administrator account

Before running the seed script, edit `server/src/seed/createAdmin.js` to replace its hard-coded default administrator email and password with private development credentials. Do not commit those credentials. Prefer refactoring the seed to read credentials from environment variables.

Run the following command **from the repository root** (the current seed script resolves `./server/.env` relative to the working directory):

```bash
node server/src/seed/createAdmin.js
```

The script creates a `STAFF_ADMIN` account if the configured email does not already exist. It does not reset an existing administrator's password.

### 7. Start the application

Open two terminals at the repository root.

**Terminal 1 – Backend**

```bash
cd server
npm run dev
```

**Terminal 2 – Frontend**

```bash
cd client
npm run dev
```

| Service | Local URL |
| --- | --- |
| Frontend | http://localhost:5174 |
| Backend | http://localhost:5000 |
| API health check | http://localhost:5000/api/health |

The backend connects to MongoDB before starting its HTTP server and background schedulers. Register a customer through the application or sign in using the initialized administrator account to configure staff, equipment and other demonstration data.

### 8. Build the frontend

```bash
cd client
npm run build
npm run preview
```

The build output is generated in `client/dist/`. Vite preview normally uses port 4173. For preview without relying on the development proxy, set `VITE_API_URL=http://localhost:5000/api` before building. Keep the backend running. Preview is intended for local build verification, not production hosting.

## API Overview

| Base endpoint | Responsibility |
| --- | --- |
| `/api/health` | API health check |
| `/api/auth` | Registration, authentication and account access |
| `/api/customer` | Customer profiles, photographer discovery, bookings and billing |
| `/api/photographer` | Photographer profiles, portfolios, availability, bookings and subscriptions |
| `/api/admin` | Administrative and financial management |
| `/api/equipment` | Equipment inventory |
| `/api/categories` | Equipment categories |
| `/api/rentals` | Rental availability, requests, approvals, returns and settlements |
| `/api/rental-agreements` | Inspections, agreement PDFs and signed document verification |
| `/api/payment-instructions` | Payment instructions |
| `/api/contact` | Contact inquiries |

Protected endpoints require a valid bearer token and, where applicable, the appropriate role:

```http
Authorization: Bearer <access_token>
```

See `server/src/routes/` for the complete route definitions and authorization requirements.

## Security and Data Integrity

- JWT-based authentication and bcrypt password hashing.
- Server-side role-based authorization and protected frontend routes.
- Mandatory password-change and photographer subscription access controls.
- CORS configuration, Helmet middleware and authentication rate limiting.
- Input validation and Mongoose schema constraints.
- Rental availability checks and controlled rental status transitions.
- Staff verification of payment receipts and signed rental documents.
- Staged refund processing and audit/activity records.

These controls are implemented for the academic application and do not constitute a production security audit.

## Testing

The repository contains a Cypress homepage smoke test and standalone backend development scripts for rental reminders, overdue reminders and agreement/return PDF generation. Postman was used during development for REST API checks.

To run frontend linting:

```bash
cd client
npm run lint
```

With the application running, execute the included Cypress test:

```bash
cd client
npx cypress run --spec cypress/e2e/home.cy.js
```

The Cypress test checks that the homepage loads and its body is visible. It is not comprehensive frontend coverage. No automated test pass rate or coverage percentage is claimed here.

Backend development scripts are located in `server/`. Review their database configuration and side effects before execution; use a disposable database and test email configuration, as reminder scripts may send emails or update records.

## Project Scope

This application was developed by Group 1 for the University of Ruhuna software development project, based on the operations of Southern Camera Rental. It is intended for academic demonstration and evaluation rather than live commercial deployment.

Before production use, review credential management, file storage, privacy, security, payment handling, backup procedures and deployment configuration. No open-source license is asserted by this README.

---

**Southern Camera Rental (SCR)** · University of Ruhuna · Software Development Project · 2026
