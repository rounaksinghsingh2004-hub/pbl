# CyberCommerce Suite

CyberCommerce Suite is a full-stack college cybersecurity project with two connected modules:

1. A realistic React + Tailwind e-commerce storefront
2. A safe defensive software supply chain monitoring dashboard

The project stays fully harmless. The included `analytics-tracker.js` file contains placeholder metadata only and is flagged by mock hash mismatch logic, not by any unsafe behavior.

## Folder Structure

```text
.
|-- backend
|   |-- package.json
|   `-- src
|       |-- app.js
|       |-- data
|       |-- monitored-files
|       |-- routes
|       |-- server.js
|       `-- services
|-- frontend
|   |-- package.json
|   |-- index.html
|   |-- postcss.config.js
|   |-- tailwind.config.js
|   |-- vite.config.js
|   `-- src
|       |-- App.jsx
|       |-- components
|       |-- pages
|       `-- services
|-- package.json
`-- README.md
```

## Module 1: E-Commerce Website

- Landing page with hero, featured products, categories, CTA buttons, navbar, and footer
- Login and signup pages with demo credentials
- Product listing with search and category filtering
- Product details page
- Cart page with checkout summary mockup
- User dashboard/profile page
- Responsive modern UI using React, React Router, and Tailwind CSS

## Module 2: Security Monitoring Dashboard

- KPI cards for monitored files, verified files, flagged files, pending review, and last scan time
- File inventory with search and filtering by status, risk, and file type
- Verification page with hash comparison
- Alerts table
- Audit logs table
- Reports page with summary cards and mock export buttons
- Settings page for project-level controls
- Sidebar navigation for dashboard pages

## Safe Suspicious File Simulation

File: `backend/src/monitored-files/analytics-tracker.js`

- Harmless placeholder metadata only
- No malware, payloads, persistence, credential theft, or harmful logic
- Dashboard marks it suspicious only when the sample `currentHash` differs from the `trustedHash`

## Demo Credentials

- Email: `demo@cybercommerce.dev`
- Password: `Demo@123`

## Website Navigation Flow

Landing page -> Product listing -> Product details -> Cart -> Login/Signup -> User profile

## Dashboard Component Flow

Overview -> File Inventory -> Verification -> Alerts / Audit Logs / Reports / Settings

## Demonstration Flow

1. Run the storefront and browse products.
2. Add one or more products to cart.
3. Login with the demo credentials.
4. Open the security dashboard.
5. Open File Inventory.
6. Inspect `analytics-tracker.js`.
7. Run verification.
8. Observe the mismatch result and generated alert.
9. Review updated KPIs, alerts, and audit logs.

## API Summary

### Auth

- `POST /api/auth/login`
- `POST /api/auth/signup`

### Storefront

- `GET /api/products`
- `GET /api/products/:id`
- `GET /api/users/:id/profile`

### Security Dashboard

- `GET /api/security/overview`
- `GET /api/security/files`
- `POST /api/security/verify`
- `GET /api/security/alerts`
- `GET /api/security/audit-logs`
- `GET /api/security/reports`
- `GET /api/security/settings`
- `POST /api/security/settings`

## Local Setup

### Backend

```bash
cd backend
npm install
npm run dev
```

Backend runs on `http://localhost:5000`

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on `http://localhost:5173`

## Deployment Notes

- Frontend can be deployed to Vercel or Netlify
- Backend can be deployed to Render, Railway, or a Node-friendly VPS
- Update `frontend/src/services/api.js` with the deployed backend URL before production deployment

## Academic Notes

- This project demonstrates trusted-hash verification in a safe, educational way.
- All data is mock JSON and in-memory state for simple local demos and zip submission.
