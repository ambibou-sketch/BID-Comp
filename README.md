# Etex Engineering - Coating Line Bid Analysis (V3)

A Vercel-ready React/Vite procurement prototype preloaded with **four actual quotation summaries** from user-provided PDFs:
- SCM / Superfici - ETEX_0058.pdf
- OSMANUV - Etex Quotation for Fiber Cement Coating Line-OSMANUV July 30,2026.pdf
- PURETE - 2026.07.15-PROPOSAL.pdf
- CEFLA - Offer_00014776-01.pdf

## Deployment
1. Extract the ZIP and commit `package.json`, `index.html`, `src.jsx`, `style.css`, `.gitignore`, `README.md` to a **private** GitHub repository.
2. In Vercel import the repo, choose Vite, build command `npm run build`, output `dist`.
3. Deploy. If an older version's browser state is present, V3 uses a new local storage key and starts with the four offers.

## Data model and pricing
- SCM: equipment EUR 2,475,300 + separately quoted installation EUR 85,950 = known EUR 2,561,250; packing, freight and other exclusions unpriced.
- OSMANUV: total EUR 1,869,534, comprising base EUR 1,801,352 + DAP freight EUR 68,182; CE and travel already included in base (not counted twice).
- PURETE: total project EUR 1,580,000, comprising base EUR 1,509,600 + DAP logistics EUR 70,400; separately priced DEKRA CE EUR 62,000 gives known EUR 1,642,000. Services already included in base.
- CEFLA: EUR 3,200,000 quoted total; FCA shipment excluded, installation included but room/board and Etex personnel excluded.
- Zero evaluation scores are **unassessed**, not evidence of poor performance. Mandatory compliance stays Unknown.
- The UI calls sum of entered components TCO for compatibility with V2, but it is only a **known-cost subtotal** until missing site and lifecycle costs are supplied.

## Features
Dashboard, tender setup, supplier cost and qualitative score editing, compliance matrix, commercial comparison, evidence table with source pages, market benchmark reference upload, risk/award review, XLSX/CSV supplier import, JSON backup, CSV comparison, TXT report.

## Security and limitations
- **Do not deploy supplier quotation data to a public site** or publish a public repository. This is client-side software with no login, access controls, encryption or audit logs. Use an approved secured environment before entering additional confidential data.
- PDF quotations are not uploaded or parsed by the web app; extracted fields are embedded in `src.jsx` as seed data. Original PDFs are not included in the ZIP.
- Market benchmark requires independent, comparable market references; no claim of fair market value is made from these four dissimilar offers.
- No actual Etex procurement authorization, technical conformity certification, or award decision is automated.

## V4 maintenance forecasting
A dedicated **Maintenance Forecast** module estimates an editable annual maintenance allowance using the supplier quoted price as a base. Illustrative assumptions: SCM 3%, OSMANUV 4%, PURETE 3.5%, CEFLA 2.5% per year; 10-year default horizon. These are **not supplier quotes, validated engineering forecasts, or market rates**. The resulting forecast is not automatically added to commercial cost fields, avoiding accidental double counting. No inflation, discounting, major overhauls, energy costs or residual values are included.
