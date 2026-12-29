# 🏍️ Bike Sales Analysis Dashboard

An interactive Power BI report exploring 2021 bike sales by product, country, month, gender and age group.

## Objectives
- Track revenue, profit, profit margin and units sold
- Compare performance across countries and products
- See how sales vary over time and across customer groups

## Dashboard Pages
| Page | Contents |
|---|---|
| **Overview** | KPI cards, monthly revenue trend, revenue by country, product and gender, units sold by age group, slicers for country, month and product |
| **Product pages (6)** | KPIs, monthly trend, revenue by country and gender for KTM 125 Duke, Pulsar 220F, Royal Enfield, Xpulse 200 White, Xpulse 200 Red and Honda Dio |

## Key Insights
Based on the source CSV (88 records), with country names standardised.

| Metric | Value |
|---|---|
| Revenue | $356,511 |
| Cost | $194,265 |
| Profit | $162,246 |
| Profit margin | 45.5% |
| Units sold | 186 |

- **United States** leads revenue ($131,844), followed by **Australia** ($108,430).
- **Xpulse 200 Blue** ($172,125) and **KTM 125 Duke** ($120,590) generate about 82% of revenue.
- **Female customers** account for about 59% of revenue.

## Data Quality Notes
The raw CSV needs cleaning before analysis:
- Country names corrupted by a find-and-replace (`United KingdoMale`, `Femalerance`, `GerMaleany`)
- Inconsistent spacing in `United States`
- Currency columns stored as text
- A misspelled column (`COUSTOMER NAME`) and product (`Pulser 220 F`)
- One missing order quantity, one zero unit cost and one zero unit price

The figures above include the last three records as they appear in the file.

## Tools
- Power BI Desktop
- CSV data source

## How to Use
1. Clone or download this repository.
2. Open `Bike_Sales_Analysis_Dashboard.pbix` in Power BI Desktop.
3. Use the slicers on the Overview page to filter the results.

## Repository Structure
```
├── Bike_Sales_Analysis_Dashboard.pbix
├── Bike_Sales_Prepare_Lab_3_4_7.csv
└── README.md
```
