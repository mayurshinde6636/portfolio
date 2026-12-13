# MAYURFLIX — Mayur Shinde Portfolio

Netflix-style portfolio website for Mayur Satish Shinde.
Everything (HTML, CSS, JavaScript) is in the single self-contained `index.html` — no build step, no dependencies to install.

## Deploy on Vercel

### Option 1: Drag and drop (easiest)
1. Go to https://vercel.com/new
2. Drag this whole folder (`mayurflix-portfolio-vercel`) onto the page, or upload the zip.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty.
4. Click **Deploy**. Done — Vercel gives you a live URL like `mayurflix-portfolio-vercel.vercel.app`.

### Option 2: Vercel CLI
```bash
npm i -g vercel
cd mayurflix-portfolio-vercel
vercel --prod
```

### Option 3: GitHub
1. Push this folder to a GitHub repo.
2. On https://vercel.com/new import the repo.
3. Framework Preset: **Other**, no build command. Deploy.

## Files
- `index.html` — the complete website (open it in any browser to preview locally)
- `vercel.json` — clean URL settings for Vercel
- `README.md` — this file
