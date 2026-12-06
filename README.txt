VERSION 0.7 — PHOTO-REAL MANDAP DESIGN

This update replaces the tiny SVG/icon decorations with a full-width, locally bundled mandap photograph on every app screen:
- Dense jasmine and orange marigold garlands
- Green mango-leaf thoranam
- Maroon and gold drapes
- Multiple glowing brass kuthuvilakku lamps
- Rich red carpet and colourful central rangoli
- Warm amber lighting

The same hero artwork appears on welcome, name entry, ready, recording, saved/thank-you, and host saved-messages screens. It is stored locally as mandap-ceremony.png and does not require internet after installation.

Also fixes several obvious typos in the carried-forward source, including Promise constructor and bottom positioning.

INSTALL:
1. Extract this ZIP.
2. Upload/replace ALL FOUR files in your GitHub repository:
   index.html
   manifest.webmanifest
   sw.js
   mandap-ceremony.png
3. Commit changes and wait for GitHub Pages deployment.
4. Open your site with ?v=07 at the end of the URL.
5. Check bottom-right host button: it should say V0.7.

Example:
https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/?v=07

IMPORTANT:
Do not clear Chrome site data or uninstall the app before exporting existing recordings. The IndexedDB database name remains MalligaiMahoganyGuestbook so existing locally stored videos are preserved.
