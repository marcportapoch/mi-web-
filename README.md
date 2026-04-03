
# Veltrax AI — Landing Page

This is a premium, modern landing page for Veltrax AI — an AI coaching platform for MOBA games (League of Legends, Wild Rift, Honor of Kings).

Files created:

- [index.html](index.html) — main page
- [css/styles.css](css/styles.css) — styling and layout
- [js/script.js](js/script.js) — small interactions and scroll reveal
- [assets/logo.svg](assets/logo.svg) — brand mark

Quick start:

Open `index.html` in a browser. For local development, run a small static server. Example using PowerShell (Windows):

```powershell
cd "c:\Users\marcp\OneDrive\Escritorio\Mi Proyecto\gamecoach-ai"
# Start a simple PowerShell HttpListener server (requires admin or appropriate privileges)
# See README for alternatives if binding fails.
pwsh -Command "Start-Process -NoNewWindow -FilePath 'pwsh' -ArgumentList '-NoExit','-Command','python -m http.server 8000'"
```

Next steps:

- Hook up backend upload/analysis endpoints
- Replace placeholder game banners and add demo media
- Improve accessibility, localization, and add tests
