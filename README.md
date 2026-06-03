# Levin Group — Homepage

Static marketing homepage for Levin Group, Inc. No build step — plain HTML, CSS, and JS.

## Files
- `index.html` — the homepage (entry point)
- `styles.css` — all styling
- `image-slot.js` — drop-in hero photo component
- `tweaks-panel.jsx` — in-page design tweak panel (loads only inside the design editor; harmless in production)
- `assets/` — local images (hero placeholder)

## Run locally
Just open `index.html` in a browser, or serve the folder:
```bash
npx serve .
```

## Deploy to Netlify
1. Push this folder to a GitHub repo.
2. In Netlify: **Add new site → Import an existing project → pick the repo.**
3. Build settings:
   - **Build command:** *(leave empty)*
   - **Publish directory:** `.` (or `site` if you committed the parent folder)
4. Deploy. Netlify serves `index.html` automatically.

`netlify.toml` is included with sensible defaults.
