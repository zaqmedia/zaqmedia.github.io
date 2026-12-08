# ZAQ Media website

Static site, live at https://zaqmedia.github.io (GitHub Pages, repo zaqmedia/zaqmedia.github.io).

## Update the site
Repo → Add file → Upload files → drag in the changed files → Commit changes. Live in 1–2 minutes.

## Moving to a custom domain later (e.g. zaqmedia.film)
1. Buy the domain, then at the registrar add:
   - `A` records for `@` → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - `CNAME` record for `www` → `zaqmedia.github.io`
2. Repo → Settings → Pages → Custom domain → enter the domain → Save, then tick "Enforce HTTPS".
3. In index.html, robots.txt and sitemap.xml replace `https://zaqmedia.github.io` with the new domain.

## Files
- `index.html`: the whole site (styles and scripts inline)
- `assets/`: icons, social share image, local video thumbnails
- `.nojekyll`: tells GitHub Pages to serve files as-is
