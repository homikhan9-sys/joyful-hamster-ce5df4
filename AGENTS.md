# AGENTS.md

- The whole site is `index.html` (inline CSS + JS). No build step; `netlify.toml` publishes the repo root.
- Goal of the project: stay lightweight. Do not add web fonts, CDN libraries (e.g. three.js), `backdrop-filter`, large blur layers or loading screens — these were removed on purpose.
- Icons are an inline SVG sprite at the top of `<body>` (`#i-wa`, `#i-ok`); reuse with `<svg><use href="#i-wa"/></svg>`.
- Images use `loading="lazy"` (except the nav logo and hero image); videos use `preload="none"`.
- `.rv` reveal animations only hide content when the `js` class is on `<html>`, so the page still renders without JS or IntersectionObserver.
- The quote calculator's rate list lives in the `RATES` object in the script; saved quotes use `localStorage` on the visitor's device.
- Media files belong in `assets/`.
