# robosvex-site — robosvex.com

Static site for **ROBOSVEX** — pre-owned industrial robots, cobots, wafer-handling robots and spare parts from South Korea (a division of SAEBO ENERGY Co., Ltd., Daejeon).

- Live: https://robosvex.com/ (GitHub Pages, `main` branch, root)
- Contact: Daehyun Kim — a01041425098@gmail.com
- Pricing: price on request (no prices published)
- Files: `index.html` (single page), `guides/`, `img/robots/`, `llms.txt`, `sitemap.xml`, `robots.txt`, `CNAME`, `404.html`, icons and `og-image.png`
- Images: `img/robots/*.webp` — representative photorealistic studio photos (unbranded, pure white background) for the hero, category cards, catalog thumbnails and guide headers. Caption on every use: "*Representative studio photo. Actual nameplate, condition, and unit photos are provided upon quotation." New catalog rows and guides should reuse these category images — do not add schematic or line-drawing SVGs.
- Structured data: Organization, WebSite, FAQPage (JSON-LD in `index.html`)

## Pages (added 2026-12-31)
- `robots/`, `cobots/`, `spare-parts/`, `consumables/` — category pages (item cards → detail pages, FAQ, CollectionPage + ItemList + FAQPage JSON-LD)
- `catalog/{slug}/index.html` — 46 individual product detail pages (spec table, representative photo + disclaimer, `Price on request`, mailto quotation button, related items, Product + BreadcrumbList + FAQPage JSON-LD)
- `assets/site.css` — shared stylesheet for the category and detail pages (base tokens taken from `index.html`)
- `index.html` cards and catalog rows link to the category and detail pages.

Note for the daily routine: when new catalog rows are added to `index.html`, also generate a detail page under `catalog/{slug}/`, add it to its category page, `sitemap.xml` and `llms.txt` (generator: `work-robosvex-detail-pages-2026-12-31/build_pages.py`).
