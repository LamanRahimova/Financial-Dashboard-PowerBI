# Financial Analysis Dashboard (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=flat-square)
![DAX](https://img.shields.io/badge/DAX-Time%20intelligence-0078D4?style=flat-square)
![Excel](https://img.shields.io/badge/Excel-Source%20data-107C41?style=flat-square)

A one-page Power BI report for **FestMan Stores**, a fictional company. It tracks sales, orders, profit, profit margin and discounts against the prior year, then breaks performance down by country, customer segment, product and discount band.

## Business questions

- How are sales, orders, profit, margin and discounts moving compared with last year?
- Which countries and customer segments are the most and least profitable?
- How much margin is lost through discounting?
- Which products drive revenue, and when do sales peak?

## Key findings

Computed from the source data in [`data/Financial Sample.xlsx`](data/Financial%20Sample.xlsx) (700 sales records, September 2013 to December 2014).

- **\$118.7M in net sales and \$16.9M in profit**, a 14.2% profit margin.
- **Government carries the business.** It brings in 44% of sales at a 21.7% margin.
- **Enterprise loses money.** The segment runs at a −3.1% margin (−\$0.6M) and is unprofitable on all six products. Every loss-making sale in the data is an Enterprise deal with a medium or high discount.
- **Heavy discounts cost margin.** High-discount sales account for 58% of all discount dollars and earn a 9.1% margin, compared with 17.9% for low-discount sales.
- **The US is the biggest market but the least profitable.** It has the highest sales (\$25.0M), the lowest margin (12.0%) and the largest share of discounts (24%). Germany has the best margin (15.7%).
- **Paseo is the best-selling product** at \$33.0M (28% of sales), ahead of VTT and Velo. Monthly sales peak in October 2014 (\$12.4M) and December 2014 (\$12.0M).
- **Growth is real but smaller than a full-year comparison suggests.** 2013 covers only September to December. Comparing the same four months, sales grew 36.9% and margin rose from 14.7% to 15.0%.

## Report walkthrough

The report is a single 1280 × 720 page with a custom color theme.

**KPI strip: current vs. prior year.** Five KPI visuals for Sales, Orders, Profit, Profit Margin and Discount. Each shows the current value, a yearly trend line, and the prior-year value as its target.

| Visual | Type | What it shows |
|---|---|---|
| Orders by Country | Bar chart | Order volume by market |
| Profit Margin by Country | Column chart | Profitability by market |
| % Discount by Discount Band | Donut chart | How total discounts split across the discount bands |
| Profit Margin by Segment and Products | Matrix | Margin for each segment, expandable to product level |
| Profit Margin by Segment | Bar chart | Profitability by customer segment |
| Sales by Year and Month | Line chart | Sales trend, with drill-down from year to month |
| Top 3 Products by Sales Amount | Bar chart | Best-selling products |

The bar, column and donut charts are sorted by their measure, largest first, so the leaders read first.

## Data

The data is Microsoft's [Financial Sample workbook](https://learn.microsoft.com/en-us/power-bi/create-reports/sample-financial-download): anonymized sales data with fictitious products, sold to five customer segments in five countries. It has 700 rows and 16 columns, including units, prices, gross sales, discounts, net sales, cost of goods sold and profit.

Column definitions and data quality notes are in the [data dictionary](docs/data-dictionary.md).

## Data model and measures

| Table | Role |
|---|---|
| `Financials` | Fact table holding the 700 rows from the workbook |
| `Date Table` | Calendar table behind the KPI trend lines and the monthly sales chart |
| `Analysis` | Measure table holding all report measures |

| Measure | Meaning | Prior-year measure |
|---|---|---|
| Sales Amount | Net sales | Sales Amount LY |
| Orders | Number of orders | Orders LY |
| Profit | Net sales minus cost of goods sold | Profit LY |
| Profit margin | Profit as a share of net sales | Profit Margin LY |
| Discount offered | Discounts given | Discount Offered LY |

The prior-year (LY) measures supply the targets for the KPI visuals.

## Repository structure

```
Financial-Dashboard-PowerBI/
├── Financial Dashboard.pbix    Power BI report (data included)
├── data/
│   └── Financial Sample.xlsx   Source data
├── docs/
│   └── data-dictionary.md      Column definitions and data quality notes
└── README.md
```

## How to open the report

1. Install [Power BI Desktop](https://learn.microsoft.com/en-us/power-bi/fundamentals/desktop-get-the-desktop). It's free and runs on Windows.
2. Download [`Financial Dashboard.pbix`](Financial%20Dashboard.pbix) and open it. The data is stored inside the file, so the report works without a refresh.
3. To refresh from the source workbook, go to **Home → Transform data → Data source settings**, choose **Change Source**, select `data/Financial Sample.xlsx`, then select **Refresh**.

## Notes

- Because 2013 contains only four months, the KPI strip's full-year comparison shows much stronger growth than the like-for-like figures above.
- The data is a public Microsoft sample, and FestMan Stores is a fictional company name, so the figures illustrate the analysis rather than a real business.

## Author

**Laman Rahimova** · [GitHub](https://github.com/LamanRahimova)

Also see my [HR Analytics Dashboard](https://github.com/LamanRahimova/HR-Analytics-Dashboard-PowerBI).
