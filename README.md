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

## Deploying

Pushing to `main` uploads `index.html` to `piesolar.com/apps/vector-extractor/` (visitors open it at `piesolar.com/tools/vector-extractor/`, inside the site's menu bar) via `.github/workflows/deploy.yml`.
It needs three repository secrets: `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD` (a cPanel FTP account rooted at `public_html`).
To redeploy without a change: Actions → Deploy → Run workflow.
