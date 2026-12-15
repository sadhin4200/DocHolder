# Doc Holder

A private document vault that runs in the browser. Save photos and PDFs by category, search them, mark favorites, set expiry dates, lock with a PIN, and back up or restore.

Files stay on your device (IndexedDB). Nothing is uploaded anywhere.

## Publish on GitHub Pages
1. Create a repository and upload `index.html`.
2. Settings > Pages > Deploy from a branch > `main` / root > Save.
3. Open the link GitHub shows after a minute.

## Offline PDF conversion (optional)
PDFs are converted to images with pdf.js. By default it loads from a CDN, so adding a PDF needs internet once. To work offline, put `pdf.min.js` and `pdf.worker.min.js` (pdf.js 3.11.174) next to `index.html`.

## Notes
The PIN is only a screen lock. Files are not encrypted. Keep your backup file safe.
