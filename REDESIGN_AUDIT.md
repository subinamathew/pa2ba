# PA2BA Hugo Redesign — Baseline Audit

**Date:** 2026-12-05  
**Hugo Version (local):** `hugo v0.154.3`  
**Netlify Pinned Version (`netlify.toml`):** `HUGO_VERSION = "0.123.7"`  
**Branch:** `main` (clean working tree)

## 1. Confirmed Findings

### Build & Configuration
- **Build Failure on Hugo v0.154.3:** Running `hugo --gc --minify` fails with:
  `ERROR deprecated: site config key paginate was deprecated in Hugo v0.128.0 and subsequently removed. Use pagination.pagerSize instead.`
- **Missing Layouts:** `themes/ananke` is configured as a git submodule in `.gitmodules` and listed in `config.toml` (`theme = ["p2b", "ananke"]`), but `themes/ananke/` is empty in this checkout. Because `layouts/_default/baseof.html` and `layouts/_default/single.html` do not exist in `layouts/`, Hugo emits:
  `WARN found no layout file for "html" for kind "page": You should create a template file which matches Hugo Layouts Lookup Rules for this combination.`
- **Multilingual Config:** `config.toml` defines `en` (`content/en`), `de` (`content/de`), and `ml` (`content/ml`).
- **Netlify Config:** `netlify.toml` publishes `public` using `hugo --gc --minify` with `HUGO_VERSION = "0.123.7"`.

### Content Inventory
- `content/en/_index.md` — Homepage intro ("Welcome. This website is meant to help anyone and everyone who struggles with pornographic addiction...") + "Try Steps" section linking to `https://stepscourse.org/`.
- `content/en/contact.md` — Contact page with ICPF (`http://www.icpfuk.com/`) and RestoringEden.de (`https://restoringeden.de/`, Facebook link).
- `content/de/_index.md`, `content/de/contact.md` — German equivalents.
- `content/ml/_index.md`, `content/ml/contact.md` — Malayalam equivalents.
- `content/posts/hello-world.md` — Placeholder Lorem Ipsum post.

### Existing Templates & Styling
- `layouts/index.html`, `layouts/_default/list.html`, `layouts/partials/site-footer.html`, `layouts/partials/card.html`, `layouts/partials/horizontal-scroll.html` use Tachyons utility classes (`ph3`, `pv4-l`, `bg-black`, `white-70`, etc.) from the Ananke theme.
- `layouts/partials/site-footer.html` contains `made with ❤️ by the missional Company` and `hello@missional.eu`, plus a call to `social-follow.html` (which is missing because `themes/ananke` is empty).
- No `layouts/_default/baseof.html`, `layouts/_default/single.html`, `layouts/partials/site-header.html`, or `layouts/partials/seo-head.html` exist in `layouts/`.

## 2. Redesign Plan
1. **Fix Hugo Config:** Replace `Paginate = 3` in `config.toml` with `[pagination] pagerSize = 3` (and note `netlify.toml` Hugo version compatibility).
2. **Self-Contained Root Layouts:** Create `layouts/_default/baseof.html`, `layouts/_default/single.html`, `layouts/partials/site-header.html`, `layouts/partials/site-footer.html`, `layouts/partials/resource-card.html`, `layouts/partials/seo-head.html`, and update `layouts/index.html` and `layouts/_default/list.html` so the site builds cleanly without depending on the missing `themes/ananke` submodule.
3. **Design System (`assets/css/custom.css`):** Implement the calm, accessible, editorial design system using CSS custom properties (`#F8FAFC` background, `#FFFFFF` surface, `#17253B` ink, `#4B5D70` muted, `#086B70` brand teal, `#D8E1E8` border), responsive grid, prose measure (`68ch`), skip-to-content link, visible `:focus-visible` states, and `prefers-reduced-motion` support.
4. **Accessibility & Semantics:** Ensure proper HTML5 landmarks (`header`, `nav`, `main`, `article`, `footer`), single `<h1>` per page, accessible mobile navigation toggle, and descriptive links.
5. **Preserve Content & URLs:** Keep all existing `content/**/*.md` files, front matter, and permalinks intact. Propose any copy improvements in `EDITORIAL_REVIEW.md`.
