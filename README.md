# ZAQ Media website

Static site for https://zaqmedia.film, hosted on GitHub Pages.

## Deploy
1. Create a GitHub repo (e.g. `zaq-website`) and upload everything in this folder, including the hidden `.nojekyll` file.
2. Repo → Settings → Pages → Source: "Deploy from a branch" → `main` / `(root)` → Save.
3. Custom domain: `CNAME` already contains `zaqmedia.film`. At your domain registrar add:
   - `A` records for `@` → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - `CNAME` record for `www` → `<your-github-username>.github.io`
4. Back in Settings → Pages, tick "Enforce HTTPS" once the certificate is issued.

## Files
- `index.html` — the whole site (styles and scripts inline)
- `assets/` — icons, social share image, local video thumbnails
- Other video thumbnails and players load from Vimeo.
