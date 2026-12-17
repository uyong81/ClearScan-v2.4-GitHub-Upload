# ClearScan v2.3 — GitHub Pages test release

Upload the contents of this folder to the root of the existing GitHub repository. Do not upload the ZIP itself.

## Changes

- Precision crop magnifier: 3x actual source pixels displayed at the top-right while dragging; thin crop edge retained.
- Text Rescue mode: local background estimation, normalized luminance, Sauvola-style local thresholds and soft text strokes. No generative reconstruction of words.
- Quick PDF: stepwise JPEG encoding, page progress in export button, and unnecessary filtered canvas caches released.
- Existing A4 Studio, enhancements, edge detection and perspective correction preserved.
- Updated service worker cache key for correct PWA updates.

## Important limitations

This release does **not** integrate the ZigZag library or a neural model. Text Rescue is our own deterministic Sauvola-inspired method and can suppress fine marks; always compare to original for sensitive documents.

The export changes reduce peak transient image-cache usage, but all cropped base canvases and the final PDF bytes are still held in process memory. This is **not yet a fully disk-backed / IndexedDB 50-page solution**. Test the required page count on your actual phone before relying on it.

Browser/device acceptance tests should cover: 3x magnifier, crop accuracy, Text Rescue vs Smart Document, 10/20/30-page export, A4 Studio and PDF opening in iOS Files and Android PDF viewer.

All processing remains local. The app caches only shell assets, not documents.


## v2.4 — Optional purpose watermark in A4 Studio

- Check **Add purpose watermark** in A4 Studio to apply your own text to all placed photos.
- Edit the purpose (e.g. `FOR CLAIM SUBMISSION ONLY`), opacity, text size and angle.
- Live preview displays a watermark on each placed photo. The export creates a separate bitmap for each photo, so the underlying scan and Quick Export remain unchanged.
- Watermark appears in the exported A4 Studio PDF even when multiple photos occupy one sheet. Unicode text uses installed browser system fonts; test Chinese glyph rendering on the device before sharing.
- The watermark is an **informational label, not a document security mechanism**. It can potentially be removed or obscured.

Deploy by extracting all files to the root of your existing GitHub Pages repository; commit the changes and refresh/reopen the installed PWA. The service-worker cache ID has been bumped.
