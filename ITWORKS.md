# IT Works — successful commands & configuration

## 2026-12-20 — default English + language switch

- Backup/move pages:
  - `cp index.html zh.html`  (keep Chinese content as zh.html)
  - `cp en.html index.html` (English becomes the default index.html)
- Added `.lang-switch` pill CSS to both `index.html` and `zh.html`
  (`.lang-switch`, `.lang-switch a`, `:hover`, `.active`).
- Swapped the old text language link for the pill toggle:
  - index.html: `EN` active -> index.html, `中文` -> zh.html
  - zh.html: `EN` -> index.html, `中文` active -> zh.html
- Added `rel="alternate" hreflang="en|zh-CN|x-default"` links to both pages.
- Replaced `en.html` with a 0s meta-refresh + `location.replace` redirect to `index.html`.
- Verification (passed):
  - `grep -n "en.html\|zh.html\|index.html\|lang-switch\|hreflang" *.html`
  - `python3 -c "from html.parser import HTMLParser; ..."` — all three HTML files parse OK.
  - `grep -n "<html lang=\|<title>\|<h1>" index.html zh.html` — correct language/title.

## 2026-12-20 — push to remote

- `git remote -v` → origin = https://github.com/wzbozz/wzbozz.github.io
- `git push origin master` → `9a8dcf5..32d87f7  master -> master` (success)

## 2026-12-21 — contact email icon + requirement form (mailto)

- Recipient confirmed: `quanpute@gmail.com`; static-site mailto-draft approach (no backend).
- Added to both `index.html` and `zh.html`:
  - `.contact-*` CSS block (fixed FAB top-right, modal/backdrop/card, form controls, focus-visible).
  - `<button class="contact-fab">` with inline envelope SVG (aria-label EN/中文).
  - `<div class="contact-modal">` with form fields name / email / topic / message,
    `data-email="quanpute@gmail.com"`, and a direct-mailto fallback link.
  - Inline JS: open/close (button, ×, backdrop, Escape, body scroll lock), submit builds
    `mailto:quanpute@gmail.com?subject=...&body=...` via `encodeURIComponent`;
    newline via `String.fromCharCode(10)`.
- Verification (passed):
  - Python `HTMLParser` parse OK for index / zh / en.
  - Extracted `<script>` blocks and `node --check` OK for both pages.
