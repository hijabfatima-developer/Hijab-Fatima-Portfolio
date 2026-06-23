# Hijab Fatima — Portfolio

Minimalist monochrome portfolio with mint green accent. Full-stack: Express backend + static HTML frontend.

## Stack

- **Frontend** — Vanilla HTML/CSS/JS (zero dependencies, instant load)
- **Backend** — Node.js + Express
- **Email** — Nodemailer (Gmail SMTP)
- **Security** — Helmet, CORS, rate limiting, input validation

## Project Structure

```
portfolio/
├── public/
│   └── index.html          # Frontend (served as static)
├── backend/
│   ├── server.js           # Express entry point
│   ├── routes/
│   │   ├── contact.js      # POST /api/contact
│   │   ├── projects.js     # GET  /api/projects
│   │   └── stats.js        # GET  /api/stats
│   ├── controllers/
│   │   ├── contactController.js
│   │   ├── projectsController.js
│   │   └── statsController.js
│   └── middleware/
│       └── validate.js     # Input validation
├── .env.example
├── package.json
└── README.md
```

## Setup

### 1. Install dependencies
```bash
npm install
```

### 2. Configure environment
```bash
cp .env.example .env
```
Edit `.env` and fill in your Gmail credentials:
- `SMTP_USER` — your Gmail address
- `SMTP_PASS` — your Gmail App Password (not regular password)
  - Go to Google Account → Security → 2-Step Verification → App Passwords

### 3. Run locally
```bash
# Development (auto-restart on file changes)
npm run dev

# Production
npm start
```
Open `http://localhost:3000`

## API Endpoints

| Method | Endpoint              | Description                    |
|--------|-----------------------|--------------------------------|
| GET    | `/api/projects`       | All projects                   |
| GET    | `/api/projects/:id`   | Single project by ID           |
| GET    | `/api/projects?category=AI` | Filter by category      |
| GET    | `/api/projects?featured=true` | Featured only         |
| GET    | `/api/stats`          | Stats + DSA breakdown          |
| POST   | `/api/contact`        | Send contact message + email   |
| GET    | `/api/contact/messages` | View received messages       |

### POST /api/contact — Request Body
```json
{
  "name": "Sara Ahmed",
  "email": "sara@example.com",
  "message": "I'd love to work with you on a project."
}
```

## Deployment

### Vercel (recommended)
```bash
npm i -g vercel
vercel
```
Add env variables in the Vercel dashboard under Project → Settings → Environment Variables.

### Railway / Render
1. Push to GitHub
2. Connect repo in Railway or Render
3. Add env variables in the dashboard
4. Set start command: `npm start`

### VPS (Ubuntu)
```bash
npm install -g pm2
pm2 start backend/server.js --name portfolio
pm2 save
pm2 startup
```

## Gmail App Password Setup
1. Enable 2FA on your Google account
2. Go to myaccount.google.com → Security → App Passwords
3. Generate a password for "Mail"
4. Use that 16-character password as `SMTP_PASS`

## Customisation
- **Projects** — edit `backend/controllers/projectsController.js`
- **Stats** — edit `backend/controllers/statsController.js`
- **Colors** — change `--mint` in `public/index.html` `:root`
- **Content** — edit sections directly in `public/index.html`
