# RFQ Dashboard (Capstone Prototype)

This repo hosts the **RFQ Dashboard** and **Milestone 1 Silo Hub** as static HTML pages.

## Files
- `index.html` → RFQ Dashboard (HTMX-enabled; mock endpoints for offline demo).
- `silo-hub.html` → Milestone 1 Silo Hub page.
- `README.md` → This file.

## View Locally
Open `index.html` or `silo-hub.html` directly in your browser.

## Deploy on GitHub Pages
1. Push these files to a public GitHub repo (e.g., `rfq-dashboard`).
2. Repo → **Settings → Pages** → *Build and deployment*: `Deploy from branch` → `main` → `/ (root)`.
3. After ~1 minute your site will be live at:
   `https://<username>.github.io/rfq-dashboard/`

## Hooking up n8n
Replace the mock HTMX endpoints in `index.html` with your **n8n webhooks**:
- `/api/kpis` → `https://your-n8n.example/webhook/kpis`
- `/api/vendor-performance` → `https://your-n8n.example/webhook/vendor-performance`
- `/api/risk` → `https://your-n8n.example/webhook/risk`
- `/api/active-rfqs` → `https://your-n8n.example/webhook/active-rfqs`
- `/api/chart-boq` → `https://your-n8n.example/webhook/chart-boq` (return a `<script>` to redraw Chart.js)

Ensure CORS is enabled on n8n for your site’s domain and use HTTPS URLs.
