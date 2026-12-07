# Super Sales | Power BI Dashboard

A four-page Power BI report by **Reem Ashraf** on a US retail sales dataset covering 2014 to 2017: sales and profitability, product sub-categories, states, delivery performance, and order risk. It was built as a practice project on a Power BI course dataset.

## Business questions

- How is the business performing overall, and how have sales and profit moved over time?
- Which products and sub-categories drive sales, and are the best sellers also the most profitable?
- Which states and customer segments bring in the most revenue?
- How much discounting is happening, and what does delivery time do to profit?
- How many orders are high risk, and is delivery performance improving?

## The data

The Excel workbook in this repository is the course dataset as it was supplied:

- **Orders** - order and ship dates, customer segment, geography, category and sub-category, sales, quantity, discount, profit, delivery days, and order risk.
- **Returns** - returned order IDs.
- **People** - the salesperson-to-region mapping.

## What the report contains

| Page | What it shows |
| --- | --- |
| Overview | Sales, profit, margin, customer and order KPIs; sales by sub-category; sales and profit by month; state map; top customers |
| Profit Dashboard | Average order value, average discount, profit margin by year, profit against delivery days by sub-category, profit versus sales by category |
| Dashboard | Order risk and lost orders, sales by year and month, sales and profit by product with profit status, orders and sales by year |
| Report Monthly | Monthly summaries and comparisons |

![Super Sales overview](super-sales-overview.jpg)

More pages: [Profit Dashboard](super-sales-profit.jpg) and [Order risk and order detail](super-sales-orders.jpg).

## What the analysis found

- About **$2.3M** in sales at a profit margin near **12.5%**.
- **Phones**, **Chairs**, and **Storage** lead sales by sub-category.
- Sales and profit grow year over year, with a clear peak at the end of the year, which points to seasonality and promotions.
- Several high-sales products are low-margin, so profit has to be tracked next to sales rather than on its own.
- The share of high-risk orders is high enough to be worth working on.
- Standard shipping is the most used method, and improving delivery cost and time would lift profit noticeably.

## Tools

Power BI Desktop, Power Query, DAX, data modelling, and Excel.

## Open and refresh

1. Download both files and open the PBIX in Power BI Desktop.
2. If refresh cannot find the workbook, open **File - Options and settings - Data source settings**, select the Excel source, and point it to the downloaded workbook.
3. Refresh the report and use the page navigation and filters to explore the data.
