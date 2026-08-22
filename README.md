# SAATHI

A starter landing page for **SAATHI** — a daily companion app concept for
farmers, bringing weather advisories, mandi (market) prices, and expert
crop advice into one place.

This is a static, dependency-free site: plain HTML, CSS, and JavaScript.
No build step, no framework — open `index.html` and it works.

> Note: this is a fresh, from-scratch starter inspired by the idea of a
> "SAATHI" farmer platform. It is not an extraction of any existing
> deployment's source code.

## Structure

```
saathi/
├── index.html        # Page markup and content
├── css/
│   └── style.css     # Design tokens, layout, and responsive styles
├── js/
│   └── script.js      # Mobile nav, scroll reveal, and demo form handling
└── assets/            # Place any images/icons you add here
```

## Running locally

Just open `index.html` in a browser, or serve it with any static server, e.g.:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Deploying

This is a static site, so it deploys as-is to:
- **Vercel** — import the repo, no framework preset needed ("Other").
- **GitHub Pages** — enable Pages on the repo, root of `main` branch.
- **Netlify** — drag-and-drop the folder or connect the repo.

## Customizing

- Colors, type, and spacing are defined as CSS custom properties at the
  top of `css/style.css` under `:root`.
- The "today's readout" panel and testimonials in `index.html` use
  placeholder content — swap in real data or wire the form in the
  "Ready when your fields are" section to your backend or a form service.

## Pushing to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## License

MIT — see `LICENSE`.
