# SEO notes for ahmedgaber.site

This repo holds the built site (dist output), served by GitHub Pages. The app is a
client-side React SPA, so a fresh build writes an empty `<div id="root"></div>` into
every page. Search crawlers that do not run JavaScript would then see no content.

What is in the live HTML now (Dec 14, 2026):

- Every page's `<div id="root">` contains a static snapshot of that page (headings,
  text, links, images). React clears and re-renders it on load, so visitors see no
  difference.
- JSON-LD on every page: `Person` + `WebSite` (+ `ProfilePage` / `CollectionPage` /
  `AboutPage` / `ContactPage`), and on case studies `CreativeWork` + `BreadcrumbList`.
- Per-page title, description, canonical, `hreflang` (en / ar / x-default), Open Graph
  and Twitter tags. Case studies use their own screenshot as the social image.
- `sitemap.xml` with `lastmod`, `robots.txt`, and an IndexNow key file for Bing.

**After any rebuild**, re-run the prerender step before pushing, or the static content
and JSON-LD disappear:

1. Build the app as usual.
2. Render each route in a headless browser (or jsdom, loading
   `assets/index-*.js` with the route's URL) and take `#root`'s innerHTML.
3. Paste it inside `<div id="root">…</div>` in that route's `index.html`.
4. Keep the `<head>` block from the live files: it carries the titles, descriptions,
   structured data and social images.
5. Update `<lastmod>` in `sitemap.xml`.
