# CINPT - Cinema Web Application

CINPT is a full web application for cinema management and online ticket booking. It includes a browser-based frontend for users and administrators, and an Express + MySQL backend API.

## Description

The entertainment industry has shifted toward digital services, changing how people interact with cinemas. CINPT modernizes this experience through an online platform where users can browse films, check showtimes, and book tickets remotely.

Unlike traditional ticket purchasing, which requires physical presence and offers limited visibility on seat availability, CINPT provides real-time reservation workflows and secure online booking. This reduces waiting time, improves transparency, and delivers a smoother cinema experience.

## Main Features

- User authentication and profile access
- Film catalog browsing
- Session and schedule consultation
- Reservation management
- Admin interface for operational management

## Architecture

### Frontend (Web UI)

Static pages served from `public/`:

- `public/index.html`: main landing page
- `public/profil.html`: user profile page
- `public/admin.html`: admin dashboard page
- `public/script.js` and `public/admin.js`: client-side logic
- `public/assets/css/style.css`: styling

### Backend (API)

Node.js + Express application with route/controller separation:

- `server.js`: application entry point used in development
- `routes/`: API route declarations
- `controllers/`: business logic
- `middleware/`: auth/admin protection
- `config/db.js`: MySQL connection setup

Main API groups:

- `/auth`
- `/films`
- `/reservations`
- `/sessions`
- `/salles`
- `/genres`
- `/debug`

## Tech Stack

- Frontend: HTML, CSS, JavaScript
- Backend: Node.js, Express
- Database: MySQL (`mysql2`)
- Authentication: JWT + `bcryptjs`
- Config: `dotenv`

## Prerequisites

- Node.js 18+
- MySQL server

## Installation

```bash
npm install
```

## Environment Variables

Create a `.env` file at project root:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=cinema_db
JWT_SECRET=your_jwt_secret
PORT=3000
```

Security note:

- `.env` must stay private and is excluded from Git.

## Run the Project

Development mode:

```bash
npm run dev
```

Then open:

- `http://localhost:3000`

## Non-Functional Requirements

- Security: secret values are stored in environment variables, access control is handled by middleware, and authentication relies on token-based flows.
- Performance: endpoints are designed for lightweight JSON responses and efficient relational queries.
- Availability: business data persists in MySQL and the web service can restart without data loss.
- Reliability: server/database operations include error handling to limit runtime failures.
- Maintainability: code is split by concerns (`routes`, `controllers`, `middleware`, `config`) to simplify updates.
- Scalability: modular API design allows adding new resources and features with minimal impact.
- Usability: the web interface and API follow consistent navigation and endpoint patterns for easier user and developer adoption.
