# InstituteManagement

A full-stack institute management system with a React + Vite frontend and an Express + PostgreSQL backend.

## Overview

This project includes:
- Institute admin dashboard with authentication
- Student registration and dashboard
- Course, faculty, student, and department management
- Stripe payment checkout flow for enrollment
- PostgreSQL backend with Express API routes
- Tailwind / shadcn-based UI components

## Features

- Institute signup/login and protected admin dashboard
- Student dashboard and registration flow
- Manage courses, faculties, students, and departments
- Secure JWT-based API authentication
- Stripe payment integration for enrollment processing
- Responsive UI with charts, tables, and forms

## Repository Structure

- `client/` - React frontend built with Vite, TypeScript, Tailwind CSS
- `server/` - Node.js backend using Express, PostgreSQL, and JWT authentication

## Setup

### 1. Server

1. Open a terminal in `server/`
2. Install dependencies:
   ```bash
   cd server
   npm install
   ```
3. Copy the example environment file:
   ```bash
   copy example.env .env
   ```
4. Update `.env` with your PostgreSQL and JWT settings:
   ```env
   PORT=3000
   POSTGRESS_PORT=your_db_port
   POSTGRESS_HOST=your_db_host
   POSTGRESS_USER=your_db_user
   POSTGRESS_PASSWORD=your_db_password
   POSTGRESS_DB=your_db_name
   JWT_SECRET=your_jwt_secret
   ALLOWED_ORIGINS=http://localhost:5173,http://localhost:3000
   ```
5. Start the server:
   ```bash
   node index.js
   ```

### 2. Client

1. Open a terminal in `client/`
2. Install dependencies:
   ```bash
   cd client
   npm install
   ```
3. Start the frontend:
   ```bash
   npm run dev
   ```
4. Open the local Vite URL shown in the terminal (usually `http://localhost:5173`).

## Usage

- Visit `/login` to log in as an institute user
- Use the institute dashboard to manage students, faculty, courses, and departments
- Visit `/student/register` for student registration
- Student dashboard is available at `/student/dashboard`

## Notes

- The server expects a PostgreSQL database and environment variables configured in `server/.env`
- If you add or change database tables, restart the server to trigger migrations
- The project uses `@stripe/react-stripe-js` and Stripe payment flows for checkout

## Technologies

- Frontend: React, Vite, TypeScript, Tailwind CSS, shadcn UI
- Backend: Express, Node.js, PostgreSQL, JWT, Stripe
- Packages: React Router, React Query, Zod, bcryptjs, dotenv, cors

## License

This repository is provided as-is. Customize it for your institute management needs.
