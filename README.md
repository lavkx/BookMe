# [BookMe]
BookME is a MERN stack SaaS booking and scheduling platform that lets businesses manage appointments, customize their booking page theme, sync availability with Google Calendar, accept payments via Stripe, and configure payout details.

## Features

- **User Authentication & Accounts** — Secure registration and login with `bcryptjs` password hashing and `jsonwebtoken` (JWT) authentication.
- **Custom Business Branding** — Unique business URL slugs, business name/description, selectable brand themes (`emerald`, `indigo`, `rose`, `amber`, `slate`), custom accent colors, and timezone configuration.
- **Google Calendar Integration** — Connect Google Calendar (`googleapis`) to sync bookings and refresh tokens.
- **Payments & Payout Details** — Stripe payment integration and payout configuration (account holder name, bank name, last 4 digits, IFSC, UPI ID).
- **RESTful Backend API** — Built with Node.js, Express, and MongoDB (Mongoose).

## Tech Stack

### Backend
- **Runtime:** Node.js (ES Modules)
- **Framework:** Express
- **Database:** MongoDB & Mongoose
- **Authentication:** `jsonwebtoken`, `bcryptjs`
- **Integrations:** `googleapis` (Google Calendar), `stripe`
- **Utilities:** `cors`, `dotenv`
- **Dev Tools:** `nodemon`, `eslint`

### Frontend
- **Framework:** React (Vite)
- **Styling:** Tailwind CSS

## Project Structure

BOOKME/
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   │   └── User.js
│   ├── routes/
│   ├── utils/
│   ├── .env
│   ├── package.json
│   └── server.js
└── frontend/
    └── 
