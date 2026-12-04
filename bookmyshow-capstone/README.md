# Book My Show — Full Stack Capstone Project

A full-stack **Book My Show** ticket booking platform built with **Node.js, Express.js, MongoDB (Mongoose), JWT, GitHub OAuth, Nodemailer, EventEmitter, and Socket.IO**.

---

## Features by Capstone Phase

1. **Phase 1 — Backend Design & Database Modelling**
   - MVC folder structure (`models`, `controllers`, `routes`, `middleware`, `services`, `events`, `sockets`).
   - Mongoose schemas for `User`, `Show`, and `Booking`.
2. **Phase 2 — Authentication & Access Control**
   - Password hashing with `bcryptjs` and stateless auth with `jsonwebtoken` (JWT).
   - GitHub OAuth 2.0 login (`/api/auth/github` & `/api/auth/github/callback`).
   - Role-Based Access Control (`user` vs `admin`) via `protect` and `authorize('admin')`.
3. **Phase 3 — CRUD, Booking Logic & Email Notifications**
   - Full CRUD for shows/events and atomic seat-locking ticket bookings (`$nin` + `$gte` in MongoDB).
   - Booking confirmation emails via **Nodemailer** (supports Gmail/SendGrid SMTP and automatically falls back to **Ethereal** test email with a live preview link if SMTP is not configured).
4. **Phase 4 — Real-Time Communication Module**
   - Node.js `EventEmitter` (`src/events/bookingEvents.js`) decoupled from **Socket.IO** (`src/sockets/socketHandler.js`).
   - Live seat availability sync across browser tabs, live activity feed, online user count, and real-time lobby chat.
5. **Phase 5 — Deployment & Documentation**
   - Ready for deployment on **Render** (`render.yaml` included) or Railway.
   - Complete API docs (`API_DOCS.md`) and Postman/Thunder Client collection (`BookMyShow_Postman_Collection.json`).

---

## Quick Start (Local)

1. **Install dependencies:**
   ```bash
   npm install
   ```
2. **Configure environment variables:**
   Copy `.env.example` to `.env` and set your `MONGO_URI` and `JWT_SECRET`.
   ```bash
   cp .env.example .env
   ```
3. **Seed sample shows & demo accounts:**
   ```bash
   npm run seed
   ```
   Seeded accounts:
   - **Admin:** `admin@bookmyshow.in` / `password123`
   - **User:** `user@bookmyshow.in` / `password123`
4. **Run the server:**
   ```bash
   npm run dev
   ```
5. **Open in browser:**
   Visit `http://localhost:5000`

---

## Setting Up GitHub OAuth (Optional for Local, Required for Phase 2 Demo)
1. Go to **GitHub → Settings → Developer settings → OAuth Apps → New OAuth App**.
2. Set **Homepage URL** to `http://localhost:5000` (or your deployed Render URL).
3. Set **Authorization callback URL** to `http://localhost:5000/api/auth/github/callback`.
4. Copy the Client ID and Client Secret into `.env` (`GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`).

---

## Deploying to Render (Phase 5)
1. Push this project to a GitHub repository (make meaningful commits per phase).
2. Create a free MongoDB Atlas cluster and copy its connection string.
3. On [Render](https://render.com), click **New → Web Service**, connect your GitHub repo, and add the environment variables from `.env.example` (`MONGO_URI`, `JWT_SECRET`, `CLIENT_URL`, `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `GITHUB_CALLBACK_URL`).
4. Once deployed, update your GitHub OAuth callback URL to `https://<your-app>.onrender.com/api/auth/github/callback`.
