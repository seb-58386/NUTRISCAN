NUTRISCAN - iPhone-first PWA prototype

INSTALL
1. Upload the contents of this folder to the root of a GitHub repository.
2. Enable GitHub Pages from Settings > Pages > Deploy from branch > main > /(root).
3. Open the HTTPS GitHub Pages URL in Safari on iPhone.
4. Allow camera access when prompted. Tap Share > Add to Home Screen.

FEATURES
- Barcode scanning using the rear camera (html5-qrcode loaded from CDN)
- Manual barcode entry fallback
- Product lookup through Open Food Facts API
- Product photo, nutrition facts, ingredients, allergens, additive notes
- Transparent prototype health score out of 100
- Local scan history, favourites and daily log

IMPORTANT LIMITATIONS
- This is a prototype, not a medical or clinically validated nutrition scoring system.
- The database may have missing, user-submitted or outdated product information. Always check packaging and allergen labels.
- Additive profiles are a small starter reference, not a complete additive database. Unknown additives are explicitly marked unverified.
- iPhone camera access requires HTTPS and user permission. The scanner library and Google Fonts are loaded from CDNs, so internet is required.
- Data is stored locally in the browser. Clearing Safari website data can erase it. This prototype does not sync across devices or back up data.
