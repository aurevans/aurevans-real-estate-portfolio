# The Aurevans Skyline - Portfolio Case Study

A single-page case study for **The Aurevans Skyline**, a luxury real-estate sales funnel demo, built by [Aurevans](https://www.aurevans.in).

**Live on GitHub Pages:** https://aurevans.github.io/aurevans-real-estate-portfolio/

**Live demo:** https://aurevans.github.io/aurevans-real-estate-demo/

![The Aurevans Skyline](shots/desktop-hero.jpg)

> **The Aurevans Skyline is a fictional project.** All prices, inventory and contact details are demo data - nothing here describes a real listing.

## What this is

- One page: `index.html` (inline CSS + vanilla JS, no build step, no dependencies)
- Design language, full website flow, mobile views and build notes
- 13 screenshots taken from the live demo
- Responsive from 320 px to 1920 px; the navbar becomes a sidebar below 860 px
- Accessible: semantic HTML, visible focus states, focus-trapped sidebar, `prefers-reduced-motion` respected
- SEO: canonical URL, Open Graph/Twitter meta, JSON-LD, `sitemap.xml` and `robots.txt`

## Files

- `index.html` - the portfolio page
- `shots/` - desktop, tablet and mobile screenshots from the live demo
- `fonts/` - self-hosted Fraunces + Manrope
- `aurevans-logo.svg` / `aurevans-logo.png` - official logo
- `favicon-32.png`, `favicon-192.png`, `apple-touch-icon.png` - icons
- `sitemap.xml`, `robots.txt`, `.nojekyll`

## Run locally

```bash
python3 -m http.server 4173
```

Then open http://localhost:4173 - or just open `index.html` in a browser.

## Licence

© 2026 Aurevans. All rights reserved. Sample project for demonstration only.
