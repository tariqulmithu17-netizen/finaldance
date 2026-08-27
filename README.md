# White Local SEO UK Website Package

This build uses one routing system throughout.

## Physical files and public URLs

- Homepage: `/index.html` -> `/`
- Internal page: `/section/page/index.html` -> `/section/page/`
- Service example: `/services/local-seo/index.html` -> `/services/local-seo/`

Internal page links are root-relative. They never expose `.html` or `index.html`, and they never use `../` or `../../`. The same clean route format is used in navigation, dropdowns, buttons, CTAs, breadcrumbs, footer links, contextual links, canonicals, sitemap entries, and internal schema URLs.

## Routing audit

Status: **PASS**

- Generated HTML pages: 46
- Internal page links checked: 1951
- Broken internal links: 0
- Routing violations: 0

See `routing-audit-summary.txt`, `routing-audit.json`, and `route-inventory.txt`.

## Deployment domain

`{{SITE_ROOT}}` remains in absolute canonical, Open Graph, schema, sitemap, and robots references until the deployed domain is supplied. The path portions already use clean folder URLs.
