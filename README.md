# DriveLedger — US Auto Loan, Trade-In Value & Sales Tax Calculator

English web tool: monthly car payment, trade-in equity (incl. negative equity), sales tax with trade-in tax credit toggle, fees, APR, 36–84 month term, extra monthly payments, amortization schedule and CSV export.
Live: https://koreansumilim.github.io/auto-loan-calc/

## Features

- Inputs: Vehicle Price, Down Payment, Trade-In Value, Amount Owed on Trade-In (negative equity), Sales Tax Rate (%), Trade-In Tax Credit toggle (state difference note), Doc/Title/Registration Fees, APR (%), Term (36/48/60/72/84), Extra Monthly Payment
- Outputs: Monthly Payment (P&I), Amount Financed, Total Interest, Total Cost, Extra Payment Interest Saved & Months Saved, Payoff Date
- Year-by-year amortization schedule table + monthly CSV download (`driveledger-auto-loan.csv`)
- Copy Summary, localStorage autosave (`driveledger.v1.state`)
- Default regression: $32,000 price · $4,000 down · $6,000 trade-in · $2,000 owed · 6.5% tax · $600 fees · 7.25% APR · 60 mo · $100 extra → financed $26,290 · P&I $523.68 · interest $4,144.65 · total cost $34,434.65 · 49 months (saves $986.15, 11 months)
- Single own-product card: ShopWidget Pack ($12) → https://standby76.gumroad.com/l/shop-widgets-pack (no ads, no affiliate links)

## Files

- `index.html` — page, inline CSS/JS, SEO meta, JSON-LD (WebApplication + FAQPage 8), SITE_CONFIG
- `a2hs.js` — shared Add-to-Home-Screen module (byte-identical to projects/shared/a2hs.js)
- `manifest.webmanifest`, `favicon.svg`, `icons/`, `previews/og.png` (1200×630)
- `robots.txt`, `sitemap.xml`, `.nojekyll`
- `tests/verify_app.py` — Playwright + independent Python model

## Verify

```bash
cd projects/auto-loan-calc && python3 tests/verify_app.py
```
