# CINPT - Cinema Backend

Node.js + Express backend for a cinema reservation project.

## Prerequisites

- Node.js 18+
- MySQL server

## Installation

```bash
npm install
```

## Environment variables

Create a `.env` file in the project root with:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=cinema_db
JWT_SECRET=your_jwt_secret
PORT=3000
```

## Run in development

```bash
npm run dev
```

The API runs on `http://localhost:3000`.

## Main routes

- `/auth`
- `/films`
- `/reservations`
- `/sessions`
- `/salles`
- `/genres`
- `/debug`

## Security note

The `.env` file is ignored by Git and should never be committed.
