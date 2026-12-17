# Lightburn Placard from PDF

Pulls the original CAD linework and text out of a solar planset PDF for LightBurn placards. No screenshots, no tracing.

1. Open the planset PDF.
2. Drag a box around the house / site plan. Red = lines that will export, blue = text lines that will export.
3. Download the LightBurn file. Lines land on layer C20, text on C06 as editable CIMPLEX text (both adjustable in the sidebar).
   Open it in LightBurn, select all, copy, paste into the placard template.

Also exports a lines-only SVG in millimetres.

Notes
- Works on vector PDFs (exported from CAD). Scanned plansets have no vectors to pull.
- Text uses the font name typed in the sidebar (default `CIMPLEX`). LightBurn must have its SHX font path set to the folder holding `CIMPLEX.SHX`.
- Everything runs in the browser; PDFs are never uploaded. pdf.js 3.11.174 loads from cdnjs.

## Deploying to cPanel

Static site: `index.html` is the whole app. Either upload it to `public_html/tools/vector-extractor/`
with File Manager, or use cPanel → Git Version Control to clone this repo; `.cpanel.yml` copies it there on deploy
(edit `CPANEL_USER` first).
