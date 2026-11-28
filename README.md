# Revu Mobile

A Bluebeam-style PDF markup editor that runs in the browser on iPhone, iPad, Android, and desktop. Your drawings stay on your device — nothing is uploaded to a server.

**Open the app:** [https://davidhalladay43-jpg.github.io/pdf-markup-editor/](https://davidhalladay43-jpg.github.io/pdf-markup-editor/)

If that page is not live yet, use this backup link: [https://raw.githack.com/davidhalladay43-jpg/pdf-markup-editor/main/index.html](https://raw.githack.com/davidhalladay43-jpg/pdf-markup-editor/main/index.html)

Add it to your home screen for a full-screen app: on iPhone/iPad use Safari Share → Add to Home Screen; on Android use Chrome’s menu → Add to Home screen or Install app.

## What you can do

- Open a PDF, pinch-zoom and pan, jump pages from the thumbnail panel, rotate a page
- Markup: pen, highlight, line, arrow, rectangle, ellipse, revision cloud, polyline, polygon, text box, callout, and stamps (Approved, Rejected, Reviewed, Revise & Resubmit, For Construction, and more)
- Text highlight, strikethrough, and underline that snap to text in the drawing
- Calibrated measurements in feet-inches (or ft, in, m, mm): length, polylength, area, angle, and count, with architectural and engineering scale presets
- Markups list with totals and CSV export
- Form fields, checkboxes, and a drawn signature
- Layers (show, hide, and assign markups)
- Compare two PDFs (red/blue overlay or side by side)
- Export a PDF with markups flattened in as vector graphics, or print
- Markups auto-save in this browser per file name; you can also save/load a markups `.json` file

## Notes

- Needs an internet connection to load pdf.js and pdf-lib from a CDN (jsDelivr).
- Markups are flattened into the exported PDF, so Bluebeam will not treat them as editable markups.
- Existing form fields already in a PDF are displayed but cannot be filled in this app.
- One measurement scale applies to the whole document.

This repo hosts the web app (`index.html`, PWA manifest, and icons).
