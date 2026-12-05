# PA2BA — Editorial & Content Review Notes

This document lists content and editorial items observed in the repository that require maintainer/content-owner review before any copy changes are published.

## 1. Footer Attribution & Contact
- `layouts/partials/site-footer.html` currently preserves the existing attribution (`made with ❤️ by the missional Company`) and contact email (`hello@missional.eu`).
- **Action:** Confirm whether `hello@missional.eu` is the intended public contact email and whether the attribution should remain as-is.

## 2. Contact Pages (`content/en/contact.md`, `content/de/contact.md`, `content/ml/contact.md`)
- `content/en/contact.md` lists:
  - **ICPF** (`http://www.icpfuk.com/`)
  - **RestoringEden.de** (`https://restoringeden.de/`, Facebook link)
- **Action:** Verify that all external partner URLs are active and still accurate, and confirm whether any additional PA2BA-specific contact channels (email/phone) should be listed separately from partner organizations.

## 3. Placeholder Post (`content/posts/hello-world.md`)
- `content/posts/hello-world.md` contains Lorem Ipsum placeholder text and is currently outside the language-specific `content/en`, `content/de`, and `content/ml` directories.
- **Action:** Confirm whether this file should be removed or replaced with real content.

## 4. Raw HTML in `content/en/_index.md`
- `hugo --gc --minify` reports:
  `WARN Raw HTML omitted while rendering "/Users/Shared/projeckt/pa2ba/content/en/_index.md"`
- **Action:** Review `content/en/_index.md` to decide whether the raw HTML block should be converted to standard Markdown or if `markup.goldmark.renderer.unsafe = true` should be enabled in `config.toml`.
