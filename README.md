# Inventory and Profitability Analysis for a Small Retail Store (BDM Capstone)

Capstone project for the IIT Madras Business Data Management (BDM) course: a data-driven analysis of inventory efficiency, sales trends and profit margins for a small women's innerwear retail store, with recommendations for the owner.

## Problem

The store had capital tied up in overstocked items, inconsistent inventory levels and unpredictable demand, all of which reduced profitability.

## Data

- Three months of sales and purchase data (July–September 2024).
- The store kept no digital records, so I collected the data by hand from carbon copies of cash memos over several visits and entered it into Excel.
- The raw sales sheet had 3,221 rows; after cleaning with pandas it had 2,270.

## Method

- **Cleaning and aggregation (Python, pandas):** cleaned the raw sheets, then built a product-level summary of monthly sales and purchase quantities and values.
- **Analysis (Excel):** brand-wise profit and margin, fixed-cost analysis, a weekly sales heatmap, sales vs purchase volume, monthly sales vs profit, weekly inventory vs sales, and Pareto and donut charts.

## Key findings

- The average profit margin across the 10 brands was about 23%, ranging from 18% to 29% by brand.
- Some brands were consistently overstocked (capital tied up in unsold stock), while others were understocked (missed sales).
- Sales and profit were highest in July and fell through August and September.

## Recommendations

1. Prioritise stock for fast-selling brands and cut orders for slow movers.
2. Restock based on observed sales trends, and clear excess stock with promotions.
3. Use historical and seasonal sales data for demand forecasting.
4. Promote high-margin brands; bundle or discount low-margin ones.
5. Run promotions on peak sales days and introduce a loyalty programme.

## Files

| File | Contents |
|---|---|
| `21f2001224 BDM CAPSTONE PROJECT PROPOSAL.pdf` | Project proposal |
| `Midterm_Proposal_21f2001224.pdf` | Mid-term submission |
| `21f2001224_Endterm_report (2).pdf` | Final report: method, results, recommendations |
| `21f2001224 BDM capstone.pptx` | Presentation slides |
| `BDM FINAL DATA.xlsx` | Raw and cleaned data, analysis sheets and charts |

## My role

Solo project: I collected the data, cleaned and analysed it, and wrote the reports and presentation.

## Tools

Python (pandas, Google Colab), Excel
