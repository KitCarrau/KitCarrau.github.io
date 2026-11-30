# kitcarrau.com

Personal site for Kit Carrau, hosted free on GitHub Pages.

## How it works

- This repo is `KitCarrau.github.io`, a GitHub user site. Pushing to `main` publishes automatically.
- `index.html` is the whole site: bio + photo. The photo is embedded as a base64 data URI in the HTML (the original is `assets/kit.webp` in Muse's workspace, kept out of the repo so the deploy stays text-only).
- `CNAME` contains `kitcarrau.com`, so GitHub serves the custom domain.
- `.nojekyll` tells GitHub Pages to serve the files as-is.

## Editing

Ask Muse to change the text or photo and it edits `index.html` here and pushes. No build step.

## DNS (Squarespace Domains, where the domain lives)

Point the domain at GitHub Pages:

- `kitcarrau.com` A records: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- `www.kitcarrau.com` CNAME: KitCarrau.github.io

GitHub issues the HTTPS certificate automatically once DNS propagates.
