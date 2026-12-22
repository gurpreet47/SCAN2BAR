# SnapCode — OCR to Instant Barcode

Single-file, mobile-friendly web app that uses your device camera (or uploaded images) to read numbers and codes via client-side OCR and instantly generate scannable 1D barcodes and QR codes.

## Privacy & Security

- **Local processing:** Camera frames and OCR run locally in your browser using Tesseract.js. No images or scanned codes are sent to any backend server.
- **External libraries:** On first load, the app fetches scripts and fonts from third-party CDNs (Tailwind CSS, Google Fonts, jsDelivr, and cdnjs).
- **Camera requirement:** Browsers require **HTTPS** (provided automatically by GitHub Pages) or `localhost` to access the camera.
