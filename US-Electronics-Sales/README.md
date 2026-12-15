# US Electronics Sales | Regional Performance

**Where did sales and profit grow together?** In the 2023 view, the East was the only region with year-over-year gains across all three measures. Profit rose 4.6%, sales rose 3.2% and orders rose 1.3%. The South took slightly more orders but earned less revenue and profit.

![2023 orders view with regional scorecards, monthly comparisons and product rankings](dashboard.webp)

[Download the report](US-Electronics-Sales.pbix) and open it in Power BI Desktop. Choose a year, then select **Sales**, **Profit** or **Orders** to compare monthly trends and product performance against the prior year.

## Regional results for 2023

| Region | Sales | Sales YoY | Profit | Profit YoY | Orders YoY |
|---|---:|---:|---:|---:|---:|
| West | 14.92M | −0.1% | 2.98M | +0.3% | −0.1% |
| South | 3.70M | −3.2% | 748.72K | −2.1% | +0.4% |
| East | 3.79M | +3.2% | 759.07K | +4.6% | +1.3% |
| North | 3.74M | +0.2% | 741.59K | −0.7% | −0.4% |

## What changed in the South?

Sales per order fell by approximately **3.6%**. Dividing the sales growth factor by the order growth factor gives `0.968 / 1.004 − 1`. In the East, the same calculation gives an increase of about **1.9%**. Both estimates use rounded growth rates from the dashboard.

Smartphone orders rose 6.1% in the South while monitor orders fell 12.3%. To investigate the decline in sales per order, compare prices and units per order within each category, then check how much the product mix changed. Order counts alone cannot establish the cause.

## Validation before making a regional decision

The West card shows 58K orders, but its monthly chart shows roughly 1.1K–1.4K per month. The monthly values appear too low to explain the annual figure. Check the West card's region filter and measure against the monthly visual before using it to calculate regional shares. The table reproduces the displayed figures without aggregating regions.

## Power BI techniques

This tutorial-based project uses DAX measures for current and prior years, a metric selector, conditional formatting for year-over-year changes and regional maps. The analysis above uses the supplied 2023 screenshot. The report includes an embedded model. No separate source dataset is included.
