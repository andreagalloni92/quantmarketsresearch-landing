# Quant Markets Research — Landing Page

Static bilingual (IT/EN) landing page for [quantmarketsresearch.com](https://quantmarketsresearch.com/),
the root domain of Quant Markets Research. It presents the publication
(daily digest, weekly review, monthly recap, quantitative research) and
links to the newsletter editions:

- Italian: https://digest.quantmarketsresearch.com/it/
- English: https://digest.quantmarketsresearch.com/

Free subscriptions open ahead of the January 2027 launch; the subscribe
buttons link to the Ghost member portal signup pages.

## Structure

Single self-contained page — no build step, no framework.

| File | Description |
|---|---|
| `index.html` | The whole page: markup, inline CSS, inline JS, SEO/Open Graph/Twitter meta, JSON-LD structured data, inline SVG favicon (data URI) |
| `og-image.png` | Open Graph / social preview image (1416×743) |
| `apple-touch-icon.png` | iOS home-screen icon, 180×180 |
| `favicon.svg` | The chart-polyline mark, extracted from the inline data URI in `index.html` |

External dependency: IBM Plex Mono from Google Fonts. Everything else is
inline or local.

## Deploy

Serve the directory as static files from the web root of
quantmarketsresearch.com (any static host or nginx container). The page
expects to be at `/`, with `og-image.png` and `apple-touch-icon.png`
alongside it. Canonical/OG URLs are absolute to
`https://quantmarketsresearch.com/`.

## Provenance

Cloned from the live site on 2026-12-19. `index.html` and `og-image.png`
are byte-identical to what the live server returned, except the
apple-touch-icon `href`, rewritten from the absolute URL to
`/apple-touch-icon.png`. Note: at clone time the live
`/apple-touch-icon.png` returned HTTP 404, so the icon in this repo comes
from the Quant Markets Research brand set; deploying this repo fixes that
404. The live `og:image` meta declares 1200×630 while the served PNG is
1416×743.
