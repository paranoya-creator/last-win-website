# Last Win — official website

Responsive multilingual landing page for the Last Win technology ecosystem.

## Included
- Responsive dark premium interface
- Animated CSS hero artwork (video/logo can be added later)
- Language detection with manual override: Russian, English, Uzbek, Dutch and Turkish
- Interactive six-category ecosystem diagram
- About, mission and humanitarian initiatives sections
- Static-site structure suitable for Cloudflare Pages

## Deploy on Cloudflare Pages
1. Open Cloudflare Dashboard → Workers & Pages → Create → Pages.
2. Choose Connect to Git.
3. Select `paranoya-creator/last-win-website`.
4. Framework preset: **None**.
5. Build command: leave empty.
6. Build output directory: `.` (the repository root).
7. Save and deploy.

Every push to the connected branch will trigger a new deployment.

## Local preview
Open `index.html` in a browser. No build step or package installation is required.

## Languages
The language selector supports automatic browser-language detection and manual selection. Add future translations in `app.js`.
