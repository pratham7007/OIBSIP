# Login Authentication System

**Internship:** Oasis Infobyte - OIBSIP  
**Track:** Web Development & Designing  
**Assignment:** Task 4  
**Level:** 2

## Objective & description

Build a full-stack authentication system with user registration, login validation, password hashing, and access to a protected dashboard page. Registration and login are handled by a Node.js + Express API; accounts and sessions persist server-side.

## Tech stack

- Node.js + Express (backend API)
- HTML5, CSS3, Vanilla JavaScript (frontend, served from `public/`)
- Node `crypto` (scrypt password hashing, timing-safe comparison)
- HTTP-only cookies for session management
- JSON file store (`data/users.json`)

## Features implemented

- Registration page: username/email and password fields + Register button
- Password validation on registration: minimum 8 characters, at least 1 number; valid email format
- Duplicate email check — error displayed if the account already exists
- Login page: email and password fields + Login button
- Incorrect credential handling: generic error message (does not reveal which field is wrong)
- Passwords are never stored in plain text — hashed with scrypt + random salt, compared with `timingSafeEqual`
- Protected `/dashboard.html`: only accessible after successful login; direct access without a valid session redirects to `/login.html`
- Logout button on the dashboard that clears the session cookie and redirects to login
- Basic form validation on both pages (no empty submissions)
- Session cookie is HttpOnly, SameSite=Lax, with expiry

## How to run / setup

1. Install Node.js.
2. From this folder run `npm install` (express is the only dependency).
3. Start the server: `node server.mjs` (or `npm start` if a start script is configured).
4. Open `http://localhost:4173/register.html` to create an account, then `http://localhost:4173/login.html` to sign in.
5. Try opening `http://localhost:4173/dashboard.html` without signing in — it redirects to the login page.

> The server binds locally and stores accounts in `data/users.json`. Session cookies are HttpOnly and expire after 7 days.

## Primary deliverable

- [`server.mjs`](./server.mjs) — Express authentication API (registration, login, session, logout, protected dashboard route)
- [`public/register.html`](./public/register.html) — registration page
- [`public/login.html`](./public/login.html) — login page
- [`public/dashboard.html`](./public/dashboard.html) — protected dashboard (server-enforced access)
- [`public/auth.js`](./public/auth.js) — frontend API calls

## Generated outputs

- [outputs/login.png](./outputs/login.png)
- [outputs/video_title_card.png](./outputs/video_title_card.png)
- [outputs/submission_post_and_script.md](./outputs/submission_post_and_script.md)
