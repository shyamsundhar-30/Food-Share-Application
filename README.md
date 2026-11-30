# FoodShare — Don't Waste Food. Share Happiness.

FoodShare is a MERN application for a college Youth Red Cross organization. Food donors publish surplus food, verified NGOs request it, YRC volunteers coordinate pickup and delivery, and coordinators supervise the process.

## Technology
- React 18, Vite, React Router, Axios, Recharts, Lucide icons
- Node.js, Express REST API
- MongoDB and Mongoose
- JWT authentication, bcrypt password hashing, role-based authorization
- Multer in-memory image uploads stored as data URLs in MongoDB (4 MB per image)

## Run locally
Requirements: Node.js 18+, MongoDB Community or MongoDB Atlas.

1. Clone the repository and install dependencies from the project root:
   ```bash
   npm run install-all
   ```
2. Copy the root `.env.example` to `server/.env`.
3. Set a MongoDB connection string and a strong random JWT secret in `server/.env`. Set `CLIENT_URL=http://localhost:5173`.
4. Start MongoDB, then start both applications:
   ```bash
   npm run dev
   ```
5. Open the frontend at http://localhost:5173. API health check: http://localhost:5000/api/health.

## Seed sample data (optional)
To create three demo accounts (donor, verified NGO and volunteer) plus example food listings, set `DEMO_PASSWORD` to a password of at least eight characters in `server/.env`, then run:
```bash
npm --prefix server run seed:demo
```
Demo emails: `donor@foodshare.demo`, `ngo@foodshare.demo`, and `volunteer@foodshare.demo`. All three use the `DEMO_PASSWORD` you configured. Use only in a development database; do not seed demo accounts into a public production database.

## Create the first coordinator (admin)
Admin accounts cannot be created through public registration. In `server/.env`, temporarily set:
```env
ADMIN_NAME=YRC Coordinator
ADMIN_EMAIL=coordinator@example.org
ADMIN_PASSWORD=Use-a-long-unique-password
```
Then run from the repository root:
```bash
npm --prefix server run seed:admin
```
Remove the ADMIN_PASSWORD value from the environment after provisioning. The admin can then sign in through the normal login page.

## Roles and workflow
- **Donor:** publish food with category, quantity, servings, preparation time, safe collection deadline, pickup address, optional photograph and mandatory food-safety declaration; view listings; cancel an unrequested listing; approve or reject incoming NGO requests.
- **NGO / receiver:** register with organization details; wait for YRC coordinator verification; browse current donations; request available food; track requests; confirm receipt after the volunteer records delivery.
- **YRC volunteer:** register; receive assignments from a coordinator; mark pickup; upload delivery proof when marking delivered. Volunteer hours are calculated from the recorded pickup and delivery timestamps.
- **Admin / YRC coordinator:** review users and NGOs, verify NGOs, approve/reject requests, assign volunteers, monitor deliveries, manage complaints, view donation/category/monthly statistics and download monthly CSV reports.

## Main API routes
- Authentication: `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`
- Donations: `GET /api/donations`, `POST /api/donations`, `GET /api/donations/mine`, `PATCH /api/donations/:id`, `DELETE /api/donations/:id`
- Requests: `POST /api/donations/:id/requests`, `GET /api/donations/requests/mine`, `PATCH /api/donations/requests/:id/status`, `PATCH /api/donations/requests/:id/assign`, `PATCH /api/donations/requests/:id/progress`, `PATCH /api/donations/requests/:id/confirm-receipt`
- Coordinator: `GET /api/admin/overview`, `GET /api/admin/users`, `PATCH /api/admin/users/:id/verify`, `GET /api/admin/requests`, `GET /api/admin/volunteers`, `GET /api/admin/complaints`, `GET /api/admin/reports/monthly.csv`
- Complaints: `POST /api/complaints`, `GET /api/complaints/mine`

## Deployment
Deploy `client` and `server` as separate Vercel projects:
- Frontend root directory: `client`; framework Vite; build `npm run build`; output `dist`; set `VITE_API_URL=https://YOUR-BACKEND-DOMAIN/api`.
- Backend root directory: `server`; `vercel.json` configures the Express function. Set `MONGO_URI`, `JWT_SECRET`, and `CLIENT_URL=https://YOUR-FRONTEND-DOMAIN`.
- Provision the admin account by running the seed command locally against the same production MongoDB database, with the production database URI in the local environment.
- After changing frontend environment variables, redeploy the frontend.

## Safety and operational notes
- The app requires preparation and safe collection deadlines and rejects expired listings/requests.
- Donors must affirm food is fresh, safely stored and suitable for distribution. This declaration is not a substitute for local food-safety rules or inspection.
- NGO request creation is blocked until a coordinator verifies the NGO.
- Delivery proof is required to mark an assigned delivery complete; NGO receipt confirmation is a separate step.
- Photos are stored as base64 data URLs in MongoDB to avoid ephemeral server filesystem storage. This is suitable only for a small demonstration; use object storage such as Cloudinary or S3 for a larger production deployment.
- Add HTTPS, database backups, email verification, rate limiting, audit logging, monitoring and a formal food-handling policy before public production use.

## Testing
The repository contains application code and setup instructions. Run the frontend production build with `npm --prefix client run build`. Run the backend with `npm --prefix server run dev` and test the API health endpoint plus the complete donor → verified NGO → coordinator approval/assignment → volunteer pickup/delivery proof → NGO receipt flow using separate test accounts.
