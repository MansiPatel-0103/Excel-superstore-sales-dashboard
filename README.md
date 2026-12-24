# Superstore Sales MIS Dashboard (Excel)

A one-page Excel dashboard that shows how a US retail company's sales and profit are trending, and where it loses money.

![Dashboard](dashboard.png)

## Business problem
Superstore sells office supplies, furniture and technology across the United States. Sales are growing every year, but nearly 1 in 5 order lines loses money. Management wants:
- a monthly view of sales and profit
- to know which regions, products and discount levels lose money
- clear actions to grow profit

**Questions answered**
1. Total sales, profit, number of orders and profit margin %
2. Monthly sales and profit trend, with the best and worst months
3. Sales and profit by region and by category
4. Which sub-categories lose money?
5. Top 10 products and top 10 customers by sales
6. How discount level affects profit

## Dataset
[Superstore Dataset on Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final): 9,994 order lines and 21 columns, January 2014 to December 2017, amounts in USD.
The raw file is in [`data/`](data/) and is never edited.

## Tools
**Excel:** Power Query, Excel Tables, pivot tables (Data Model, distinct count), PivotCharts, slicers, SUMIFS, XLOOKUP, dynamic arrays (SORT, UNIQUE), GETPIVOTDATA, conditional chart formatting

## Steps
1. **Cleaned the data with Power Query**
   - Imported the CSV with US date settings. On an Indian-locale PC, about 4,000 dates would otherwise swap day and month without warning, and 5,952 would stay as text
   - Restored the leading zero in 449 postal codes (6824 → 06824)
   - Removed 1 duplicate order line (9,994 → 9,993 rows)
   - Fixed special characters in 278 product names (Windows-1252 encoding)
2. **Added helper columns:** Year, Month Start (`EOMONTH`), Ship Days, Margin % (`IFERROR`), Discount Band (nested `IF`), Loss Flag
3. **Built 8 pivot tables** on the Data Model: monthly trend, region, sub-category, discount band, top 10 products, top 10 customers and KPIs (distinct count of orders)
4. **Built a one-page dashboard:** 4 KPI cards linked to the pivots, 4 PivotCharts with losses highlighted in red, and Year, Region and Category slicers connected to every pivot
5. **Wrote the insights** on an Insights sheet. Every number there is calculated with `SUMIFS` and `XLOOKUP` from the cleaned table

## Key insights
- **Overall:** $2.30M in sales, $286.4K in profit and 5,009 orders, a **12.5%** profit margin
- **Growth:** sales grew **52%**, from $484K in 2014 to $733K in 2017, and profit rose from $50K to $93K
- **Discounts destroy profit:** orders with discounts above 20% lost **$135.4K** in total (a **−37.3%** margin), while orders with no discount earned $321.0K
- **Loss-making products:** **Tables lost $17.7K** over 4 years on $207K of sales, the biggest loss of any sub-category. Bookcases (−$3.5K) and Supplies (−$1.2K) also lose money
- **Furniture** sold $742K but kept only **2.5%** as profit, against 17% for Office Supplies and Technology
- **Regions:** Central has the lowest margin at **7.9%**, compared with 14.9% in West

## Recommendations
1. **Cap discounts at 20%.** Orders discounted above 20% lose money overall.
2. **Review pricing and discounts on Tables and Bookcases**, or stop selling the products that keep losing money.
3. **Investigate discounting in the Central region**, which has the lowest margin.
4. **Plan stock and marketing for September to December**, the busiest months of the year.

## Files
| File | What's inside |
|---|---|
| `superstore_dashboard.xlsx` | Sheets: Dashboard, Insights, Data (cleaned table) and the pivot tables (P_...) |
| `dashboard.png` | Dashboard screenshot |
| `data/Sample - Superstore.csv` | Raw dataset from Kaggle |

**To explore:** download the Excel file, open the **Dashboard** sheet and click the Year, Region or Category slicers. Every chart and KPI updates.

## Author
**Mansi Patel** · MSc Business Intelligence and Analytics
[LinkedIn](https://www.linkedin.com/in/mansipatel01) · [GitHub](https://github.com/MansiPatel-0103)
