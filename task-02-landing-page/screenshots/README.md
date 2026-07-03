# PageSpeed Screenshot — Instructions

Lighthouse CLI was run locally against `http://localhost:3456` (see `lighthouse-report.json` for full results).

## Before submission

1. Deploy `index.html` to GitHub Pages, Netlify Drop, or run `npx serve .` locally.
2. Open https://pagespeed.web.dev/
3. Enter your hosted URL.
4. Run **Mobile** analysis.
5. Save the screenshot as `pagespeed-mobile.png` in this folder.

The page is built for 90+ mobile performance:
- Zero external requests (no fonts, images, or CDN)
- System font stack only
- Inline CSS and JS in a single file
- No render-blocking resources
- Minimal DOM (~80 lines of markup)
