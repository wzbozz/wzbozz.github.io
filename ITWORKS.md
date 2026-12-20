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
