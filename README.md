# Voice Expense Tracker – PWA

A voice-powered expense tracker that works offline as a native-like Android app.

## How to Install on Android

### Option A – Host on GitHub Pages (Free, Recommended)
1. Create a free account at github.com
2. Create a new repository (e.g. `my-wallet`)
3. Upload all 4 files: `index.html`, `sw.js`, `manifest.json`
4. Go to Settings → Pages → Source: "main branch" → Save
5. Your app URL will be: `https://YOUR_USERNAME.github.io/my-wallet/`
6. Open that URL in Chrome on your Android phone
7. Tap the "Install" banner that appears, or tap ⋮ → "Add to Home Screen"

### Option B – Host on Netlify (Drag & Drop)
1. Go to netlify.com and sign up free
2. Drag the entire folder onto the Netlify dashboard
3. Get your URL and open it in Chrome on Android
4. Install via the banner or Chrome menu

### Option C – Local test with Python
```bash
cd pwa-expense-tracker
python3 -m http.server 8080
# Open http://localhost:8080 in Chrome
```
Note: Service worker requires HTTPS in production (GitHub Pages / Netlify handle this).

## Features
- 🎙️ Voice input — hold mic, speak, release
- 🧠 AI parsing via Claude (needs internet)
- 💾 Offline storage via localStorage (no internet needed)
- 📲 Installable as Android home screen app
- ⚡ Works fully offline after first load (service worker)

## Files
- `index.html` — Full app (HTML + CSS + JS, no build needed)
- `sw.js` — Service worker for offline caching
- `manifest.json` — PWA config for Android install
- `README.md` — This file
