# Travel Web CRUD

A full-stack educational application with a React frontend and an Express REST backend for managing travel destinations and user records.

## Stack

React · Node.js · Express · Sequelize · MySQL · Argon2

## Project structure

- `frontend/` — React UI, pages and components
- `backend/` — Express server, routes, controllers, Sequelize models and configuration

## Run locally

Requires Node.js and MySQL. Review the database configuration at `backend/config/database.js` and use local development credentials only.

Terminal 1:

```bash
cd backend
npm ci
node index.mjs
```

The API runs on port 5000. Terminal 2:

```bash
cd frontend
npm ci
npm start
```

The frontend runs on port 3000. Dependency directories are intentionally excluded from Git; package manifests and lockfiles are the source of truth.

## Core routes

`GET /destinasi`, `GET /destinasi/:id`, `POST /destinasi`, `PATCH /destinasi/:id`, `GET /users`, `POST /users`.

This is a legacy classroom project. Full integration testing requires a configured local database; this cleanup does not claim that a full runtime test was completed.
