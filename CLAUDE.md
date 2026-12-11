# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The Busilis website (architecture & interior design studio, busilis.co.uk). It is plain hand-written static HTML with one stylesheet. There is no build step, package manager, generator, JavaScript bundle or test suite.

## Running it locally

Every link and asset uses root-relative paths (`/assets/style.css`, `/areas/harrow/`), so the folder must be served as the web root. Opening a file with `file://` breaks styles and links.

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/. Pages are `<dir>/index.html`, so URLs end in a slash.

## Deploying

The site is published with GitHub Pages from the `main` branch of `busilis-uk/busilis-uk.github.io` (git remote `github`); a push to `main` redeploys it. It is served at `https://busilis-uk.github.io/` for now. The custom domain is deliberately not set yet, because setting it makes `busilis-uk.github.io` redirect to `busilis.co.uk`, which still points at the old WordPress server. The domain is registered at names.co.uk, but its DNS is hosted by Safetech Hosting (the old WordPress host). Decided: at launch the DNS moves to names.co.uk, so cancelling Safetech cannot take down email (Google Workspace). At launch: recreate every record at names.co.uk with apex A records 185.199.108.153–185.199.111.153 and `www` CNAME `busilis-uk.github.io` in place of the WordPress A record, copy the email records (MX, SPF, `_dmarc`, `default._domainkey`) and the `google-site-verification` TXT unchanged, switch the name servers to names.co.uk's, then add a `CNAME` file containing `busilis.co.uk`, set the domain in the repo's Pages settings, and enforce HTTPS once the certificate is issued. `404.html` is the not-found page.

- The site is indexable: `robots.txt` allows everything and points at `sitemap.xml`. Only `404.html` keeps `noindex`.
- Images formerly hot-linked from the WordPress site live in `/images/site/`. In `og:image` and JSON-LD they are absolute `https://busilis.co.uk/images/site/...` URLs; elsewhere they are root-relative.
- The contact pages (`contact-us/`, `fr/contact/`) have no form for now; visitors use email, phone or WhatsApp. The removed form posted to Web3Forms (`https://api.web3forms.com/submit`, which works on any static host) and needs a real `access_key` if it comes back. Its styles (`.contact-form`) are still in `assets/style.css`.

## Structure

- Each page is self-contained: the header, nav, footer and JSON-LD blocks are copied into every `index.html`. A change to shared markup (nav item, footer, contact details) has to be made in every file; use `grep -rl` to find them all.
- English pages live at the root; French pages live under `/fr/` with French slugs (`/about-us/` ↔ `/fr/a-propos/`, `/our-services/` ↔ `/fr/services/`, `/projects/` ↔ `/fr/projets/`, `/areas/` ↔ `/fr/quartiers/`). Only some pages have a French counterpart. The pairing is declared in three places that must stay in sync: each page's `<link rel="alternate" hreflang>` tags, the `xhtml:link` entries in `sitemap.xml`, and the nav's `FR`/`EN` link.
- `/areas/*` are local SEO landing pages, one per London area; `/hampstead/`, `/tufnell-park/`, `/temair-house/` are project case studies (not to be confused with `/areas/hampstead/`).
- `llms.txt` is a plain-language summary of the business and page list for AI crawlers; update it, together with `sitemap.xml`, when pages are added, removed or renamed.
- Pages carry schema.org JSON-LD (`ProfessionalService`, `FAQPage`, etc.). FAQ text in JSON-LD should match the visible FAQ on the page.
- `assets/style.css` uses CSS variables in `:root` (`--gold`, `--gold-text`, `--ink`, `--text`, `--soft`, `--max`, ...). Use `--gold-text` for any gold text or white-on-gold fill on light backgrounds (it passes WCAG AA); the lighter `--gold` fails there and is for lines, borders and text on the dark footer only. Pages link it as `/assets/style.css?v=5`; bump the `v=` number in every page after changing the CSS so browsers drop the cached copy. Fonts are Baskervville, Inter and Jost.
- The mobile menu is a CSS-only checkbox toggle (`#nav-toggle`); below 960px the checkbox is visually hidden but stays focusable, so keyboard users can open it with Space. Never set it to `display:none` there. The site uses no JavaScript besides JSON-LD.
- Everything is © Busilis Ltd, all rights reserved (see `LICENSE`). Every HTML page starts with `<!doctype html>` followed by a `<!-- © 2026 Busilis Ltd. All rights reserved. See LICENSE. -->` comment, and `assets/style.css` opens with the same notice. Add it to new pages, and update the year in all of them, plus `LICENSE` and the footer, together.
- Pages show photos as WebP (`*.webp`, long edge at most 1800px, made with `cwebp -q 78`), and every `<img>` carries its real `width` and `height`. The original JPEG/PNG files stay next to them for `og:image` and JSON-LD. When adding a photo, make its WebP copy and size attributes the same way. Keep `<title>` (and `og:title`) at 60 characters or fewer.
- `/gallery/` and `/category/{flat-tufnell-park,house-hampstead,temair-house}/` are redirect pages for old WordPress URLs (an instant meta refresh plus a canonical link, `noindex`). They are not real pages: keep them out of `sitemap.xml` and `llms.txt`.
- When a page's content changes, set its `<lastmod>` in `sitemap.xml` to that day. Mechanical edits made to every page (a version bump, a notice) do not count.
- Fonts are self-hosted in `assets/fonts/` (Latin subsets, `@font-face` at the top of `style.css`, Jost and Inter preloaded on every page). They are under the SIL OFL, not the site LICENSE.
