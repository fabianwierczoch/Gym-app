# Hypertrophy Tracker — iPhone Offline PWA

Self-contained Progressive Web App (zero external CDNs, works 100% offline) for your **5-Day Natural Split** (`Push A / Pull A / Rest / Push B / Pull B / Legs & Abs / Rest`, 82 sets/week), calibrated to your Basic Fit Amsterdam numbers.

## 60-Second Deploy Options (Free, Permanent, HTTPS)

### Option A: Cloudflare Pages (Fastest — Drag & Drop)
1. Unzip `hypertrophy-pwa.zip`.
2. Go to **Cloudflare Dashboard → Workers & Pages → Create → Pages → Upload assets**.
3. Drag the unzipped folder (`index.html`, `manifest.json`, `sw.js`, PNG icons) and deploy.
4. Open the generated `https://...pages.dev` URL in **Safari** on your iPhone.

### Option B: GitHub Pages
1. Create a GitHub repo, upload all files from the unzipped folder to the repo root.
2. Go to **Settings → Pages → Deploy from a branch (`main` / `root`)**.
3. Open `https://<username>.github.io/<repo>/` in **Safari** on your iPhone.

### Option C: Self-Host on a VPS (Nginx / Caddy)
Drop the unzipped folder into any HTTPS web root (e.g., `/var/www/workout/`). All paths are relative (`./`), so it works at either root `/` or a subfolder `/workout/`.

## Install on iPhone (Full-Screen App)
1. Open your HTTPS URL in **Safari** (not Chrome/in-app browser).
2. Tap **Share** (or `⋯` → **Share** on newer iOS Safari layouts).
3. Tap **Add to Home Screen**, keep **Open as Web App** enabled, and tap **Add**.
4. Launch **Hypertrophy** from your Home Screen. Your logs persist locally across phone restarts and work completely offline.
