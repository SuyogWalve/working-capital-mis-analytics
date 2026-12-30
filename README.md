# Working Capital and Cash Conversion Cycle: Dairy and FMCG Peers

Peer comparison of DSO, DIO, DPO and Cash Conversion Cycle (CCC) for five listed companies, FY22 to FY26.
Companies: Hatsun Agro, Heritage Foods, Parag Milk Foods, Britannia Industries, Nestle India.

## Data
- Source: screener.in (public data), standalone figures, Rs. crore.
- Metrics used: Sales, Raw Material Cost, Receivables (Debtors), Inventory, Trade Payables.
- Trade Payables are not in the Excel export, so they were entered from the Balance Sheet on screener.in.

## Method
- Excel Power Query: five exports cleaned into one long table (Company, FY, Metric, Value, Days). 125 rows.
- Power BI and DAX: DSO, DIO, DPO and CCC measures built with CALCULATE.
- DSO = Receivables / Sales x Days. DIO = Inventory / Raw Material Cost x Days. DPO = Trade Payables / Raw Material Cost x Days. CCC = DSO + DIO - DPO.
- Year-end balances (not averages). Raw Material Cost is the COGS proxy.

## FY26 results (days)
| Company | DSO | DIO | DPO | CCC |
|---|---|---|---|---|
| Hatsun Agro | 0.17 | 33.56 | 18.61 | 15.13 |
| Heritage Foods | 5.36 | 34.08 | 20.51 | 18.93 |
| Parag Milk | 22.51 | 95.97 | 31.76 | 86.72 |
| Britannia | 8.01 | 40.21 | 58.74 | -10.52 |
| Nestle India | 5.19 | 102.89 | 126.55 | -18.47 |

## Key findings
- Parag Milk has the longest cycle (pooled 86.33 days), driven by inventory days.
- Hatsun's CCC spiked to 72.95 days in FY24 (reason not verified) and fell to 15.13 in FY26.
- Heritage's CCC fell from 29.88 to 18.93 days, mainly as payable days rose.
- Britannia and Nestle run negative cycles because supplier credit exceeds inventory plus receivables.

## Limitations
- Raw Material Cost understates total COGS, so DIO and DPO are overstated for Nestle and Britannia. Read the comparison as a trend within each company.
- Nestle changed its year end from December to March. FY24 covers 15 months (456 days used). FY22 and FY23 are December year ends.
- Pooled figures = sum of five years' balances / sum of five years' flows x 365.

## Files
- Project3_WorkingCapital.pdf, p3.pbix, P3_Clean.xlsx, images/

## Dashboard
![Overview](images/page1_overview.png)
![Peer comparison](images/page2_peer_comparison.png)
![Insights](images/page3_insights.png)
