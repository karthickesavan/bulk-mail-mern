# Bulk Mail MERN

Full-stack bulk email app: React + Vite frontend, Express API, MongoDB, JWT admin login and Nodemailer SMTP delivery.

## Local setup
- Node.js 20+
- Copy server/.env.example to server/.env and configure MongoDB and SMTP.
- Run npm install in server and client directories.
- Run npm run seed:admin from server once.
- Start API with npm run dev in server.
- Start UI with npm run dev in client.

## Deployment
GitHub Pages hosts the static React frontend only. Deploy the Express API to Render and use MongoDB Atlas for the database. Configure VITE_API_URL as a GitHub repository variable with the Render API URL ending in /api. Configure the server environment variables in Render. Set CLIENT_ORIGIN to the GitHub Pages origin.

## API
POST /api/auth/login
GET /api/auth/me
POST /api/emails/send
GET /api/emails/history
GET /api/health

SMTP accepted means accepted by the configured mail server, not confirmed inbox delivery. Use this application only for consent-based communication. Never commit secrets. Gmail SMTP requires an App Password.
