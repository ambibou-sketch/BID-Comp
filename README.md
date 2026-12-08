# Etex-inspired Procurement Bid Analysis (prototype)

A React + Vite single-page app ready for deployment to Vercel.

## Deploy
1. Extract this ZIP and upload its files to the root of a new GitHub repository.
2. In Vercel choose **Add New > Project**, import the GitHub repository.
3. Framework preset: **Vite**; Build command: `npm run build`; Output directory: `dist`.
4. Click **Deploy**.

## Local development
`npm install` then `npm run dev`.

## Features
Tender setup, supplier management, editable costs and scoring, mandatory compliance matrix, TCO and budget variance, risk and award recommendation, CSV/TXT reports, JSON import/export.

## Important limitations
- Sample data is **fictional** and must be replaced.
- All data is stored in browser localStorage. No login, database, audit log, role permissions, encryption at rest, SAP/SharePoint connection, or server-side controls.
- Do not enter confidential or live supplier bid information in this publicly deployable prototype.
- Scoring weights are illustrative, fixed in source code, and not confirmed Etex policy. Commercial score is manually assigned and is not a formula based on bid price.
- Award recommendations are provisional and require procurement, technical, legal and delegated authority approval.
- No actual PDF quotation extraction or document evidence storage.

## Version 2: offer import and market benchmarking
- Starts with an **empty tender** (no dummy suppliers). Existing version 1 local data is not automatically migrated. Export old data as JSON and import it in the new app if needed.
- In **Suppliers**, download the Excel template and import supplier offers from `.xlsx`, `.xls`, or `.csv`. One supplier per row. Missing compliance evidence stays unverified.
- In **Market Benchmark**, download the market reference template and import independent reference prices. The app calculates the median and each offer's percentage deviation. It uses a configurable comparison basis (base price or TCO) and a clearly illustrative ±10% screening band.
- **PDF offers are not parsed**. Extract key fields manually into the template before import. Uploaded files are processed in the browser and are not stored as documents.
- Market reference prices are **user-provided**, not live market data; validate scope, date, geography, currency, Incoterms and technical equivalence before drawing conclusions.
