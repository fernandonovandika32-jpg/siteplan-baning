# Siteplan Mobile App

A PWA-enabled siteplan viewer with Firebase Realtime Database sync.

## Files
- `index.html` — main app and PWA UI
- `manifest.json` — PWA metadata
- `sw.js` — service worker for offline caching
- `icon.svg` — app icon for install prompt

## Deploy
You can deploy this app to any static hosting provider.

### GitHub Pages
1. Create a GitHub repository and push this folder.
2. Enable GitHub Pages from the repository settings.
3. Set the source to `main` branch and `/root` or `docs/` folder.
4. Visit the published URL.

### Netlify / Vercel / Firebase Hosting
1. Connect your repo to Netlify, Vercel, or Firebase Hosting.
2. Use the default build settings (no build command required).
3. Deploy the site.

## Install as mobile app
- Open the deployed site in Chrome or Edge.
- Tap the browser menu and choose `Install app` or `Add to Home screen`.
- On iOS Safari, use `Share > Add to Home Screen`.

## Notes
- The app must be served over HTTPS to support PWA install.
- The app should work offline after the first load.
