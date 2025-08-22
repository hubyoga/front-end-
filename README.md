# Advanced E‑Commerce Frontend (React + Vite + Tailwind + Redux Toolkit)

A modern, production‑ready front‑end template for an e‑commerce app.

## Features
- React 18 + Vite (fast dev/build)
- Tailwind CSS design system
- Redux Toolkit state (cart + products)
- Product list with search, category filter, and sort
- Product detail page
- Cart page with quantity control and demo checkout
- Responsive, clean UI

## Quick Start
```bash
npm install
npm run dev
# build
npm run build && npm run preview
```

## Deploy
- **GitHub Pages (static):**
  - Add `"base": "/<repo-name>/"` in `vite.config.js` if needed.
  - Build: `npm run build`
  - Push `dist/` to `gh-pages` branch or use `peaceiris/actions-gh-pages` GitHub Action.

- **Vercel/Netlify:** Import the repo, build command `npm run build`, output `dist`.

## Customize
- Edit `src/data/products.js` for your catalog.
- Add API integration later (Spring Boot, Node, Firebase). Replace static data with fetch calls.
- Add auth/checkout integrations easily.

---
Made for quick upload to GitHub and clean demos.
