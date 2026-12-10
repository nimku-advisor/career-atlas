# Nimish K Unnikrishnan — Executive Support & People Operations Profile

This package contains the complete, self-contained website and all downloadable assets for Nimish K Unnikrishnan's profile.

## Directory Structure

```text
├── index.html                                        # Complete responsive website (HTML + CSS + JS)
├── Nimish-K-Unnikrishnan-Resume.pdf                  # Latest ATS-optimized PDF resume
├── Nimish_Unnikrishnan_People_Operations_Coordinator.pdf # Resume alias (for backward compatibility)
├── Nimish-Kalathil-Unnikrishnan-Profile.pdf          # Profile alias (for backward compatibility)
├── Rays_VFX_Poster_Categorisation_Strategy.docx     # 13-Poster campaign strategy document
├── People-Operations-Sample-Pack-Fictional-Data.docx # Northwind SOP pack
├── Northwind_Joiner_Leaver_Tracker.xlsx              # Excel operations model
├── intro-video.mp4                                   # 60s pitch video
├── intro-poster.jpg                                  # Video preview thumbnail
├── rays3d-academy-campaign.mp4                       # Rays 3D launch reel video
└── README.md                                         # Deployment and hosting guide
```

---

## Hosting Options

### 1. Static Web Hosting (Netlify, Vercel, Cloudflare Pages, GitHub Pages)
Simply drag-and-drop or upload the contents of this folder:
* **Netlify:** Drag and drop this folder directly into [app.netlify.com/drop](https://app.netlify.com/drop).
* **Vercel:** Run `vercel deploy` or import the repository.
* **GitHub Pages:** Push this folder to a GitHub repository, go to **Settings > Pages**, and select the `main` branch root.

### 2. Standard Web Server (Nginx / Apache)
Copy all files to your web root (e.g. `/var/www/html/`):
```bash
cp * /var/www/html/
```
Ensure your web server configuration serves `index.html` as the directory index.

### 3. Local / Lightweight Python Server
To test or serve locally on any machine:
```bash
python3 -m http.server 8000
```
Open `http://localhost:8000` in your browser.

### 4. Docker (Nginx)
```bash
docker run -d -p 80:80 -v $(pwd):/usr/share/nginx/html:ro nginx:alpine
```
---

## Key Features & Assets Included
* **Client Advisor at LegalStanley:** Featured at the top of work history with ERP and client consultation workflows.
* **Independent Sales Representative at Ardwell Advisory:** AI research workflows and executive coordination.
* **Rays 3D Academy Launch:** 13-poster funnel matrix and playable video reel modal.
* **People Operations at Shah Technical:** 60 engineering hires sourced, 40% onboarding acceleration, Resumefox compliance.
* **Executive Engagement at Ceomitra:** 29% conversion, 100% C-suite attendance.
* **Zero Broken Links:** All local downloads, videos, and external links (LinkedIn, YouTube, Behance, Medium, Instagram) are fully linked and tested.
