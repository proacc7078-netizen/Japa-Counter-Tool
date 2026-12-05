# Japa-Counter-Tool

Japa Count Calculator — a mobile-first tool for Japa Yajna group admins to calculate daily japa totals from WhatsApp chat exports.

## Usage

1. Export your WhatsApp group chat as a `.txt` file (or `.zip` if WhatsApp provides a ZIP archive).
2. Open the app in your mobile browser.
3. Tap "Upload Chat Export" and select the `.txt` or `.zip` file.
   - For `.zip` archives, the app automatically extracts the chat text file — no manual extraction needed.
4. Tap "Calculate Japa Total" to see the verified total instantly.
5. Optionally expand "Parsed entries" or "Ignored lines" to audit the results.

## Features

- Accepts `.txt` and `.zip` WhatsApp chat exports
- Automatic ZIP extraction in-browser (no upload, no server)
- Multiple parsing formats: `30*108 = 3240`, `30×108`, bare numbers ≥108, keyword-prefixed (`japa: 3240`)
- Kannada and Devanagari numeral support
- Math verification and auto-correction for multiplication typos
- Expandable audit trails for parsed and ignored entries
- Zero data leaves your device; works offline after first load

## Deployment

The app is a single HTML file (`japa-count.html` or `index.html`). Deploy to any static host (Netlify, GitHub Pages, Vercel) or open directly in a browser.