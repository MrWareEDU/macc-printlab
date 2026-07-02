# 🖨️ PrintLab — MACC 3D Print Request Portal

A full-featured 3D print job management system for teachers and lab admins at MACC.

## Features

- **Teacher submission wizard** — 3-step form with STL upload, 3D preview, and auto-fill from URL or filename
- **STL/design file storage** — uploaded files (up to 50MB) are stored in the browser's IndexedDB and downloadable by admins from the queue
- **Live print queue** — admins approve/reject jobs with drag-to-reorder, status updates, and email notifications
- **Admin new-job alerts** — every admin account is emailed automatically when a print, laser, or CAD request is submitted (EmailJS), and logged-in admins get a browser notification (🔔 in the nav)
- **Machine schedule** — assign 3D print and laser jobs to time slots on the Bambu X1C and H2D, with next-free-slot auto-scheduling and conflict detection
- **Filament inventory** — Bambu Lab catalog with stock tracking and shopping list generation
- **Admin insights** — charts and tables broken down by department and teacher
- **Monthly reports** — printable usage summaries
- **Teacher status page** — teachers check their own job status by email
- **Saved templates** — reuse common print requests
- **Build volume warnings** — alerts if STL exceeds Bambu X1C limits

## Admin Accounts

| Name | Email | Temp Password |
|------|-------|---------------|
| Robert W. | robertw@macc.nsw.edu.au | `Orbit#4821` |
| Thomas Rodriguez | thomas.rodriguez@macc.nsw.edu.au | `Prism#7364` |

Both accounts will require a password reset on first login.

---

## Local Development

```bash
# Install dependencies
npm install

# Start dev server (opens at http://localhost:5173)
npm run dev

# Build for production
npm run build
```

## Deploy to GitHub Pages

### First-time setup

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Under **Source**, select **GitHub Actions**
4. Push any commit to `main` — the site builds and deploys automatically

Your site will be live at:
```
https://YOUR-USERNAME.github.io/REPO-NAME/
```

### Automatic deploys

Every push to `main` triggers a new build via the GitHub Actions workflow in `.github/workflows/deploy.yml`. No manual steps needed after setup.

---

## Data Storage

Data (requests, uploaded STL/design files, admin accounts, inventory) is stored in the browser's **IndexedDB** — each device has its own independent queue by default. Uploaded files up to 50MB are kept and can be downloaded by admins.

For a shared queue visible to multiple admins on different devices, connect [Supabase](https://supabase.com) (free tier) via **Queue → Shared Queue** — the setup modal includes the SQL to paste. Files up to ~3.7MB sync to the shared queue; larger files stay on the device they were uploaded from.

---

## Roadmap

- [x] Supabase integration for shared real-time queue
- [x] Email sending via EmailJS (no server required)
- [x] Job scheduling on the X1C printer and H2D laser
- [ ] Google Drive file storage for STL uploads
- [ ] Google Sign-In via Workspace for Education
- [ ] Bambu printer live status via local LAN API

---

## Tech Stack

- [React 18](https://react.dev)
- [Vite](https://vitejs.dev)
- [Three.js](https://threejs.org) — 3D STL preview
- [Recharts](https://recharts.org) — admin charts
- GitHub Actions + GitHub Pages — CI/CD
