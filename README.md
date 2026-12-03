# NextGen Design & Developers Ltd — Static Site

Static (HTML/CSS/JS only) copy of the NextGen Design & Developers Ltd website, built from the Flask templates in `pythonicshariful/NextGen-Design-and-Developers-Ltd` so it can be hosted free on GitHub Pages — no server, no database, no domain needed.

Live: https://pythonicshariful.github.io/NextGen-Design-and-Developers-Ltd-Static/

## Pages

- Home, About, Management, Properties, Landowner, Referral Program, Contact
- One detail page per project under `properties/<sku>.html` (8 projects)

## How to enable GitHub Pages

1. Repo Settings → Pages → Source: Deploy from a branch
2. Branch: `main`, Folder: `/ (root)` → Save
3. The site appears at the Live URL above within a few minutes.

## What is different from the Flask version

- No admin panel (`/admin`), no login, no database. Admin templates and all Python code were NOT copied.
- Contact / inquiry forms use `mailto:info@nddlbd.com` (opens the visitor's email app) — a static host cannot receive form POSTs. Connect Formspree / a similar service if you want in-browser submission.
- Only assets actually referenced by the pages / linked CSS are included (unused WordPress-era files from the original repo were left out).
- Testimonials section is empty, matching a fresh database (no testimonials were seeded in the original).

## Source

Original (Flask, unchanged): https://github.com/pythonicshariful/NextGen-Design-and-Developers-Ltd
