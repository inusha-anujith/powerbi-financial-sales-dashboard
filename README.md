# Financial Sales Dashboard (Power BI)

An interactive sales dashboard built in **Power BI** using Microsoft's [Financial Sample dataset](https://learn.microsoft.com/power-bi/create-reports/sample-financial-download) (2013–2014). This was my first Power BI project, built entirely in the Power BI web service on a Mac.

![Dashboard screenshot](dashboard.png)



https://github.com/user-attachments/assets/2e7b9925-72e4-4f8f-a33a-8ac86d8a90ed



## What the dashboard shows

| Visual | Purpose |
|---|---|
| KPI cards | Total sales, total profit and profit margin % |
| Line chart | Monthly sales, 2013 vs 2014 |
| Bar chart | Profit by product |
| Column chart | Sales by country |
| Segment slicer | Filters every visual by customer segment |

## Key findings

- **Total sales of $118.7M produced $16.9M profit, a 14.2% margin.**
- **Paseo is the most profitable product** ($4.8M), more than twice Carretera ($1.8M).
- **Sales are spread evenly across five countries** ($20.9M–$25.0M), with the United States highest and Mexico lowest.
- **October and December 2014 were the strongest months**, while November dropped sharply.

## Skills used

- **Power Query:** loading and checking data types
- **Data visualisation:** cards, line, bar and column charts, slicers, cross-filtering
- **DAX:** a Profit Margin measure

```DAX
Profit Margin = DIVIDE(SUM(financials[Profit]), SUM(financials[Sales]))
```

- **Report design:** theme, layout, data labels and consistent formatting

## What I learned

My first sales trend combined both years by month, so September–December (which exist in both 2013 and 2014) looked much bigger than they really were. Splitting the line by year fixed it. A chart can look right and still mislead, so checking the data behind every visual matters.

## Tools

Power BI (web service) · Power Query · DAX
