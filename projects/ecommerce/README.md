# E-commerce Revenue & Profitability Analysis

**Tools:** Microsoft Excel 365 · Power Query · Power Pivot · DAX  
**Project type:** Portfolio / training case study

## Objective

Build an executive dashboard to assess recorded sales, profit, customer segments, order-status mix and operational risks, and translate the analysis into practical recommendations.

## Approach

- Prepare and transform transaction data using Power Query.
- Model Orders and Calendar tables with a one-to-many relationship.
- Build 24 reusable analytical measures in DAX and interactive PivotTables, charts and slicers.
- Compare monthly performance, revenue concentration, order values and loss-order rates.

## Dashboard preview

![Completed Excel dashboard showing six headline KPIs, sales and profit trends, order share, loss rates and revenue concentration](dashboard.png)

The original dashboard screenshot is included. The live Excel workbook is not yet available in this repository.

## Headline results

The figures below are displayed in the original dashboard screenshot; they describe the training dataset, not independently verified company financial results.

| Metric | Dashboard value |
| --- | ---: |
| Net sales | $105,739,089 |
| Reported profit | $30,494,094 |
| Profit margin | 28.84% |
| Total orders | 200,000 |
| Average order value | $528.70 |
| Total customers | 69,728 |

## Interpretation and recommendations

- Monthly recorded sales peak in November in the displayed dashboard: plan capacity and inventory around observed demand patterns.
- Revenue is concentrated in the leading categories: review category profitability and diversification opportunities.
- Lower order-value bands show a higher loss-order rate: test minimum basket values and product bundles.
- Analyse cancellation, returns and payment exceptions separately: recorded net sales are not necessarily collected revenue.

These observations are descriptive rather than causal. Changes such as discount limits should be piloted and monitored, not adopted based on correlation alone.

## Data and limitations

This case study uses a 2026 e-commerce transaction dataset. The source workbook and raw transactions are not included; source attribution and redistribution rights should be confirmed before sharing data. The dashboard covers one year, the profit definition needs further validation and some order statuses may overlap with payment or return risks.

## Repository contents

- [Dashboard screenshot](dashboard.png) — original project preview.
- Live workbook, reusable DAX measure definitions and data-source documentation — pending publication after review.

[Back to the portfolio](https://github.com/alfiyafidhu)
