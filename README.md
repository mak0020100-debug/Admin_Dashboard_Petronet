# Petronet LNG Budget Dashboard (Node.js)

A responsive, interactive dashboard prototype based on the uploaded Budget Application workbook and dashboard screenshots.

## Run
1. Install Node.js (LTS).
2. Extract this ZIP.
3. Open the extracted folder in Terminal / PowerShell.
4. Run `npm start` (no npm install is required; it uses Node's built-in HTTP server).
5. Open `http://localhost:3000`.

## Included
- Financial Year selector (2024-25 to 2027-28)
- All Budgets / OPEX / CAPEX view selector
- OPEX and CAPEX location-wise donut charts
- Quarter selector (All quarters, Q1-Q4)
- Proposed vs previous budget vs quarterly/expected vs actual bar comparison
- Budget movement and actual-vs-budget tables
- Click a location in either donut-chart legend or comparison chart to drill down
- Location-level breakdown of proposed, previous, Q1-Q4 and actual figures
- Back-to-all-locations control
- Responsive layout for desktop and mobile

## Data
The figures shown are the sample values from the Dashboard sheet of the supplied workbook. They are illustrative prototype data and should be reconciled with the final approved SAP / Finance data before production use.

## Note
This is a front-end dashboard prototype with a lightweight Node.js static server. It does not include authentication, database persistence, or live SAP integration.
