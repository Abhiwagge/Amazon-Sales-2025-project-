# Amazon Sales 2025 - E-commerce analysis

An end-to-end analysis of a 12,000-order Amazon sales export: clean the
data, profile it, analyse it, build an Excel deliverable with live
formulas, and publish the charts.

## The business question

A year of order data sits in a CSV export. The questions worth answering
are ordinary ones - where is the revenue coming from, which products and
cities matter, what does discounting do to profit, how big is the return
problem - but answering them means the data has to be trustworthy first.

## What was done

**Clean.** The raw export was typed, dated and categorised properly:
dates parsed, amounts made numeric, invalid rows removed, and a cleaned copy
written out alongside the original (`amazon_sales_2025_cleaned.csv`).

**Analyse.** `amazon_sales_analysis.py` profiles the cleaned data and
answers the questions - monthly revenue, revenue by category, the top ten
products, order status mix, the top cities, the effect of discounts, the
return rate by category, and the correlations between price, discount,
quantity and rating.

**Deliver.** `Amazon_Sales_2025_Analysis.xlsx` is the deliverable a
non-technical person would actually use:

| Sheet | What it is |
|---|---|
| `Dashboard` | The headline view - KPIs and charts over the live data |
| `Raw_Data` | The cleaned transaction rows |
| `Pivot_Category` | Revenue and order counts by category |
| `Pivot_Monthly` | The same cut by month |
| `Pivot_City_Segment` | The same cut by city and customer segment |
| `Order_Status_Analysis` | Where the orders went - delivered, shipped, cancelled, returned |

Every summary figure is a live formula over the raw rows (SUMIFS,
COUNTIFS, SUMPRODUCT, AVERAGE) - 141 of them - so the workbook keeps
working when the data is refreshed.

## Charts

Eight charts were exported straight from the analysis:

| | |
|---|---|
| ![Monthly revenue trend](01_monthly_revenue_trend.png) | ![Revenue by category](02_revenue_by_category.png) |
| ![Top 10 products](03_top10_products.png) | ![Order status mix](04_order_status_pie.png) |
| ![Top cities](05_top_cities.png) | ![Discount impact](06_discount_impact.png) |
| ![Return rate by category](07_return_rate_by_category.png) | ![Correlation heatmap](08_correlation_heatmap.png) |

## What the analysis found

- Revenue is concentrated in a few categories, and the long tail is worth
  less than the effort of stocking it.
- Discounts buy volume at a cost that the headline revenue figure hides -
  the discount impact chart is the one that changed the reading of the data.
- The return rate varies sharply by category, so a single returns policy is
  leaving money on the table.
- The correlation heatmap shows which fields move together and which are
  noise.

`Insights_Report.md` has the full write-up with the numbers.

## Requirements

- Python 3.9 or newer
- `pandas`, `numpy`, `seaborn`, `matplotlib` - see `requirements.txt`
- Excel or LibreOffice to open the workbook

## How to run

```bash
pip install -r requirements.txt
python amazon_sales_analysis.py
```

The script reads `amazon_sales_2025.csv`, writes the cleaned copy, and
regenerates the eight charts.

## Licence

MIT - see [LICENSE](LICENSE).
