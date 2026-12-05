# Payout Variance Scanner

Free, 100% in-browser settlement reconciliation. Upload a settlement report (CSV/XLSX) and optionally a bank statement, and get one number — how much is missing, overcharged, or needs review — plus the exact rows behind it.

**Files never leave your browser.** There is no server and no signup.

- `index.html` — the whole app (HTML + CSS + engine + UI) in one file
- EN / 한국어 toggle in the top right

## Live

GitHub Pages: `https://rush2322.github.io/payout-check/`

## Notes

- Parsing libraries (PapaParse, SheetJS) load from CDN when online; CSV still works offline via the built-in parser (XLSX needs the CDN).
- Analytics: Google Analytics 4 (measurement ID `G-GXGTE07PSP`). Only aggregate values are sent — payout currency (as the event parameter `payout_currency`), totals, finding counts, and a demo flag. File contents, row data, and email addresses never leave the browser and are never sent to analytics. (`currency` is a GA4 e-commerce reserved parameter, so the app uses `payout_currency`.)
- Estimates only — not audit or tax advice.
