# Portfolio — Sakshham R. Sahai

A single-page portfolio site styled as a cockpit HUD / avionics display, built with plain HTML/CSS/JS (no build step, no dependencies beyond Google Fonts).

## What's in here

```
index.html                          → the whole site (self-contained)
assets/Sakshham_Sahai_Resume.pdf    → downloadable resume (linked from nav + contact section)
```

## Deploy to GitHub Pages (repo: sakshhamrsahai.github.io)

1. Create (or open) the repo named exactly `sakshhamrsahai.github.io` on GitHub — this special name makes GitHub serve it at the root domain automatically.
2. Copy `index.html` and the `assets/` folder into the repo root.
3. Commit and push to the `main` branch:
   ```bash
   git add index.html assets
   git commit -m "Add portfolio site"
   git push origin main
   ```
4. In the repo, go to **Settings → Pages**, and under "Build and deployment" set **Source: Deploy from a branch**, **Branch: main / (root)**. Save.
5. Give it a minute — your site will be live at `https://sakshhamrsahai.github.io`.

If you'd rather host this as a project page instead of your root user site (e.g. `username.github.io/portfolio`), any repo name works — just enable Pages the same way from Settings.

## Editing content later

Everything lives in `index.html` — there's no CMS or data file. To update:
- **Projects** → look for `<div class="project" ...>` blocks; each one is self-contained (title, stat readouts, bullet list).
- **Skills tags** → `<div class="skill-tags">` blocks under the Skills section.
- **Contact links** → search for `mailto:` and `linkedin.com` to update.
- **Resume file** → replace `assets/Sakshham_Sahai_Resume.pdf` with a new PDF of the same filename, or update the `href` values that reference it.

## Notes

- No phone number is on the public page by design — only email and LinkedIn are exposed.
- The boot-sequence animation respects `prefers-reduced-motion` and shows content immediately for users with that setting on.
- Fully responsive down to mobile; the top nav links collapse on narrow screens (resume button stays visible).
