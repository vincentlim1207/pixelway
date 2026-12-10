Pixelway 像素间 — static website
================================
Files: index.html (redirects to Main.dc.html), Main.dc.html (home), App.dc.html (workspace), support.js (page runtime).
No build step, no server code. Everything runs in the visitor's browser.

Publish (free):
  Netlify:           app.netlify.com/drop  -> drag this whole folder in.
  Cloudflare Pages:  Workers & Pages -> Create -> Pages -> Upload assets -> drop this folder.
  GitHub Pages:      push this folder to a repo, enable Pages.
Keep all four files in the same folder. Open index.html (or Main.dc.html) as the entry point.

Notes:
- Flipbook share links and Google sign-in are not included in this version.
- Text-only PDFs can't be read yet (scanned / picture-based PDFs work).
- Fonts load from Google Fonts (needs internet).
