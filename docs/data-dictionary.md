# Data dictionary: Financial Sample

| | |
|---|---|
| **File** | [`data/Financial Sample.xlsx`](../data/Financial%20Sample.xlsx), sheet `Sheet1`, Excel table `financials` |
| **Source** | Microsoft Power BI sample data: [Download the Financial Sample Excel workbook](https://learn.microsoft.com/en-us/power-bi/create-reports/sample-financial-download) |
| **Size** | 700 rows × 16 columns, no missing values |
| **Period** | Monthly, September 2013 to December 2014 |
| **Grain** | One row per monthly sales record |

## Columns

| Column | Type | Description | Values / range |
|---|---|---|---|
| Segment | Text | Customer segment | Channel Partners, Enterprise, Government, Midmarket, Small Business |
| Country | Text | Country of sale | Canada, France, Germany, Mexico, United States of America |
| Product | Text | Product name (fictitious) | Amarilla, Carretera, Montana, Paseo, Velo, VTT |
| Discount Band | Text | Discount tier, as a share of gross sales | None (0%), Low (1–4%), Medium (5–9%), High (10–15%) |
| Units Sold | Decimal | Units sold | 200 – 4,492.5 |
| Manufacturing Price | Whole number | Manufacturing price per unit (one price per product) | 3 – 260 |
| Sale Price | Whole number | Selling price per unit | 7 – 350 |
| Gross Sales | Currency | `Units Sold × Sale Price` | 1,799 – 1,207,500 |
| Discounts | Currency | Discount amount | 0 – 149,677.50 |
| Sales | Currency | Net sales: `Gross Sales − Discounts` | 1,655.08 – 1,159,200 |
| COGS | Currency | Cost of goods sold | 918 – 950,625 |
| Profit | Currency | `Sales − COGS` | −40,617.50 – 262,200 |
| Date | Date | First day of the sales month | 2013-09-01 – 2014-12-01 |
| Month Number | Whole number | Month of `Date` | 1 – 12 |
| Month Name | Text | Month name of `Date` | January – December |
| Year | Whole number | Year of `Date` | 2013, 2014 |

## Data quality notes

- **2013 is a partial year.** It only has September to December (175 rows), while 2014 has all twelve months (525 rows). Full-year comparisons between the two years overstate growth.
- **`Sales` has a leading space in the header** (`" Sales"`) in the source file. Trim it when loading.
- **`Discount Band` stores the text `None`** for undiscounted rows (53 rows). Some tools, pandas for example, read this as a missing value.
- **`COGS` is not derived from `Manufacturing Price`.** `Units Sold × Manufacturing Price` matches `COGS` in only 23% of rows, so cost analysis should use `COGS` directly.
- **58 rows are loss-making** (negative `Profit`). All of them are Enterprise sales with a Medium or High discount.
