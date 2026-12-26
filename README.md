# Coffee Shop Sales Dashboard (Power BI)

**Question:** When do the coffee shops sell the most, and which products and stores bring the most sales?

A one-page Power BI dashboard on 149,116 sales from 3 stores, January to June 2023.

![Dashboard](images/dashboard.png)

## What the data shows
- Mornings are busiest: 8 am to 10:59 am brings about 37% of sales
- Monthly sales doubled, from $81,678 in January to $166,486 in June
- Coffee brings 39% of sales and tea 28%
- The 3 stores are almost equal, at 33% to 34% each

## Steps
1. Loaded the Excel file and cleaned it in Power Query (data types, blanks, duplicates)
2. Added 6 columns, such as `Amount`, `Hour` and `Month`
3. Wrote 5 DAX measures, such as `Total Sales` and `Average Order Value`
4. Built 4 cards, 3 charts, 1 table and 3 slicers

## Files
| File | Use |
|---|---|
| `Coffee Shop Sales.pbix` | The report. Opens in Power BI Desktop |
| `Step_by_Step_Guide.pdf` | How to build it, with pictures |
| `Formulas_and_Code.pdf` | Every formula explained |
| `data/Coffee Shop Sales.xlsx` | The dataset |
| `Coffee Shop Sales.pbip`, `.Report`, `.SemanticModel` | The same report saved as text files |

## Limits
- Six months of data, so it cannot show whether the rise is seasonal
- No cost column, so it shows sales and not profit
- Every row has its own transaction number, so the average order value is per product line

## Dataset
Maven Analytics, [Coffee Shop Sales](https://mavenanalytics.io/data-playground/coffee-shop-sales) (public domain). The company, Maven Roasters, is fictional.
