# FoodShare — Don't Waste Food. Share Happiness.

A MERN-stack food donation and distribution platform designed for a college Youth Red Cross organization. Donors publish surplus food, NGOs request it, and volunteers coordinate collection and delivery.

## Stack
- React 18 + Vite, React Router, Axios, Tailwind CSS configuration, Recharts, Lucide icons
- Node.js + Express REST API
- MongoDB + Mongoose
- JWT authentication, bcrypt password hashing, role-based middleware
- Multer image uploads (JPEG/PNG/WebP, 5 MB maximum)

## Run locally
Requirements: Node.js 18+, MongoDB Community or MongoDB Atlas.

1. Clone this repository and install dependencies:
   ```bash
   npm run install-all
   ```
2. Copy `.env.example` to `server/.env` and set `MONGO_URI`, a strong `JWT_SECRET`, and `CLIENT_URL=http://localhost:5173`.
3. Start MongoDB.
4. Run both apps from the project root:
   ```bash
   npm run dev
   ```
5. Open http://localhost:5173. API health: http://localhost:5000/api/health.

## Roles and current workflow
- **Donor:** register, create a food listing with preparation/expiry times and safety declaration, review incoming requests and approve/reject them.
- **NGO:** register with an organization name, browse/filter live donations and request available food.
- **Volunteer:** account role is supported; approved request assignment and collection/delivery progress endpoints are available for coordinator workflows.
- **Admin:** admin role is enforced by backend authorization middleware; admin accounts should be provisioned securely by the project operator, not through public registration.

Core endpoints:
- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`
- `GET /api/donations`, `POST /api/donations`, `GET /api/donations/mine`
- `POST /api/donations/:id/requests`, `GET /api/donations/requests/mine`
- `PATCH /api/donations/requests/:id/status` (donor/admin)
- `PATCH /api/donations/requests/:id/assign` (admin; body: volunteerId)
- `PATCH /api/donations/requests/:id/progress` (assigned volunteer; collected/delivered)
- `GET /api/donations/stats/summary`

## Important production notes
This is an initial working project foundation, not a production-certified food safety or logistics service. Configure HTTPS, a strong secret, managed MongoDB backups, cloud object storage, email verification, rate limiting, audit logs and monitoring before public deployment. NGO verification, complaint handling, delivery proof, volunteer-hour records, monthly CSV reports and richer admin UI are planned extensions. Expired listings are marked unavailable when the donation listing endpoint is queried; requests are rejected after expiry.

## Environment
See `.env.example`. Never commit real secrets or production credentials.