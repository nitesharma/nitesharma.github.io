# nitesharma.github.io

Portfolio site for Nitesh Sharma. Static HTML and CSS, served by GitHub Pages
straight from `main`. No build step, no JavaScript, no third-party requests.

## Files

- `index.html` — the page
- `styles.css` — all styling; design tokens live in `:root`
- `fonts.css` — `@font-face` declarations for the two self-hosted families
- `fonts/` — Darker Grotesque and JetBrains Mono, woff2, latin + latin-ext
- `favicon.svg` — NS mark

## Editing

Edit `index.html` and `styles.css` directly and push to `main`; GitHub Pages
redeploys in a minute or two.

Typefaces are self-hosted on purpose: the page makes no request to Google
Fonts, so no visitor's IP is handed to a third party just to render text.

## History

This replaced a compiled Flutter web build from December 2021 that had no
source in the repo. That build is intact at `7347881` and can be restored with:

```bash
git checkout 7347881 -- .
```
