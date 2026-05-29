# Moonyversal — Site (Vercel Deploy)

A static, single-file presentation of the Moonyversal brand bible. One `index.html` plus the reference images it points to. No build step. No framework. No dependencies.

## Folder layout

```
moonyversal-site/
├── index.html
├── vercel.json
├── .gitignore
├── README.md
└── voice-and-visual/
    └── reference-assets/
        ├── assets/        (Moony brand: cash note, logo mark)
        ├── characters/    (Yote and Astronaut identity references)
        ├── location/      (The Desert, The Desert Market)
        └── props/         (Yote's Rocket)
```

The asset paths inside `index.html` match this tree exactly, so nothing in the HTML needs to be edited.

---

## Deploy to Vercel

### Option A — CLI (fastest)

If you don't have the Vercel CLI:
```bash
npm i -g vercel
```

Then from inside this folder:
```bash
cd moonyversal-site
vercel
```

Follow the prompts:
- Set up and deploy? `Y`
- Which scope? Pick your account
- Link to existing project? `N`
- Project name? `moonyversal` (or whatever you want)
- In which directory is your code located? `./`
- Override settings? `N`

When it finishes you'll get a preview URL. To promote to production:
```bash
vercel --prod
```

### Option B — GitHub + Vercel dashboard

1. Push this folder to a new GitHub repo (the `moonyversal-site/` folder can be the repo root).
2. Go to [vercel.com/new](https://vercel.com/new).
3. Import the repo.
4. Framework Preset: **Other** (Vercel will detect static).
5. Build Command: leave empty.
6. Output Directory: leave empty (Vercel will serve from root).
7. Click **Deploy**.

### Option C — Drag and drop

1. Zip the `moonyversal-site/` folder.
2. Go to [vercel.com/new](https://vercel.com/new) → drag the zip in.
3. Done.

---

## Local preview

To check the site locally before deploying, run any static server from inside this folder. A few options:

```bash
# Python (already on most macOS / Linux machines)
python3 -m http.server 8000
# then open http://localhost:8000

# Node
npx serve .

# Vercel CLI (matches production routing rules)
vercel dev
```

> ⚠️ **Don't open `index.html` directly with `file://`** — the browser will block some image loads because of path encoding around the space in "The Desert.png" and "The Desert Market.png". Always serve through `http://localhost:PORT`.

---

## What's in `vercel.json`

- `cleanUrls: true` — drops the `.html` extension from URLs
- `trailingSlash: false` — keeps URLs without trailing slashes
- **Cache headers** on `/voice-and-visual/*` so the images get long-lived browser caching (`max-age=31536000, immutable`)
- **Security headers** site-wide: `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Frame-Options: SAMEORIGIN`

---

## Updating the deployed site

If you change `index.html` or any image inside the Moonyversal bible and want it on the live site:

1. **Re-copy the changed files** into this folder, keeping the same relative paths.
   For example, if you regenerate `Yote-Identity-v1.png`:
   ```bash
   cp ../Moonyversal-Bible/voice-and-visual/reference-assets/characters/Yote-Identity-v1.png \
      ./voice-and-visual/reference-assets/characters/Yote-Identity-v1.png
   ```
2. **Re-deploy:**
   ```bash
   vercel --prod
   ```
   (or git push if you wired up the GitHub integration — Vercel will auto-deploy)

---

## Notes

- The hero "moon" graphic and the visor treatment circles in the Astronaut section are pure CSS — they don't require any image files.
- The "stars" backdrop is a CSS radial-gradient pattern, also no image needed.
- The grain overlay is an inline SVG data-URI, no separate file.
- That's why this deploys as a clean static folder with just **eight** image files.
