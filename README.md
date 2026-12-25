# CoupleJuice — Fresh Juice Recipes

**CoupleJuice** ([couplejuice.com](https://couplejuice.com)) is a quiet, well-written juice recipe hub: exact ingredient lists, step-by-step preparation instructions, pantry notes, and per-recipe community discussions.

## Structure

- `/index.html` — Home page with live search, category filtering, pantry guide, and recipe directory
- `/recipes/index.html` — All recipes index
- `/recipes/<slug>/index.html` — Individual SEO-optimized recipe pages with clean URLs
- `/assets/styles.css` — Shared stylesheet
- `/assets/covers/*.svg` — Recipe cover artwork
- `/sitemap.xml` & `/robots.txt` — Search engine indexing configuration

## SEO & Structured Data

- Tailored `<title>` and `<meta name="description">` per recipe
- Semantic HTML (`<h1>` recipe title, `<h2>` ingredients & instructions, descriptive `alt` text)
- Open Graph and Twitter Card meta tags for social sharing
- `schema.org/Recipe` JSON-LD structured data on every recipe page

## Community Discussions (Giscus)

Each recipe page embeds [Giscus](https://giscus.app/) mapped by `pathname` to GitHub Discussions on `Sollarise/couplejuice-recipes` (`General` category), giving every recipe its own discussion thread.

## Deployment

Deployed as a static site on **Cloudflare Pages** (build command: none, output directory: `/`).
