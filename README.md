# E-commerce Controlling & KPI Dashboard

**SQL (SQLite) · Excel · Power BI**

I built this project to practise the kind of work a controlling or BI team does every month: take messy raw data, clean it, turn it into a clear data model, and answer simple management questions with numbers. I used real data from a Brazilian online marketplace (about 100,000 orders).

![Power BI dashboard](docs/screenshots/powerbi_dashboard.png)

## The questions I wanted to answer

1. How much revenue did the business make, from how many orders, and what is the average order value?
2. How did revenue develop month by month?
3. Which product categories and regions bring the most revenue?
4. Is 2018 on budget, and if not, where does it miss the plan?

## Results in short

For delivered orders from January 2017 to August 2018 (currency: Brazilian real, BRL):

| KPI | Value |
|---|---|
| Revenue | 13.18 M |
| Orders | 96,211 |
| Average order value | 137 |
| Customers | 93,104 |

- **2017 was a growth year, 2018 was flat.** Revenue rose through 2017 and peaked in November 2017 (+52% vs October, most likely Black Friday). In 2018 it stayed between about 0.83 M and 0.98 M per month.
- **No single category dominates.** The biggest one, health and beauty, is only about 9% of revenue.
- **Revenue is concentrated in one region.** São Paulo alone brings 38% of revenue. São Paulo, Rio de Janeiro and Minas Gerais together bring about 63%.

### Budget vs actual 2018

![Budget vs actual 2018](docs/screenshots/budget_vs_actual_2018.png)

This was the most interesting part for me. From January to August 2018 the business made 7.22 M against a budget of 7.21 M, so it looks perfectly on plan (100.1%). But the monthly view tells a different story: from June every month is below budget, and the gap grows (91%, 90%, 84%). The total hides that growth has stopped, which is exactly what a monthly report should catch early.

*The chart shows the results from my Excel file `excel/budget_2018.xlsx`.*

## How I built it

```
raw CSV files ──► SQLite (clean + star schema) ──► KPIs in SQL
                                     │
                                     ├──► Excel: budget vs actual 2018
                                     └──► CSV export ──► Power BI dashboard
```

| Step | File | What I did |
|---|---|---|
| Load | `sql/00_load_raw_data.sql` | Imported 6 raw CSV files into SQLite and checked the row counts |
| Explore | `sql/01_explore_data.sql` | Looked at the date range, order statuses and orders per month |
| Data quality | `sql/02_data_quality_checks.sql` | Checked for duplicates, missing dates, missing categories and orders without items |
| Clean | `sql/03_clean_data.sql` | Fixed data types with `CAST`, turned empty values into NULL, added English category names |
| Model | `sql/04_data_model.sql` | Built a star schema: `fact_sales` with `dim_product`, `dim_customer` and `dim_date` |
| KPIs | `sql/05_kpis.sql` | Calculated the KPIs, monthly growth with `LAG` and shares with `SUM() OVER` |
| Export | `sql/06_export_for_powerbi.sql` | Exported the 4 model tables as CSV for Power BI |
| Budget | `excel/budget_2018.xlsx` | Budget vs actual with `SUMIFS`, variance, achievement % and conditional formatting |
| Dashboard | `powerbi/ecommerce_dashboard.pbix` | Relationships, DAX measures, KPI cards, revenue trend, top 10 categories, date filter |

### Data model in Power BI

![Star schema in Power BI](docs/screenshots/powerbi_star_schema.png)

One fact table with 110,197 order items, connected many-to-one to products, customers and dates. The measures are simple on purpose:

```DAX
Total Revenue = SUM(fact_sales[revenue])
Total Orders  = DISTINCTCOUNT(fact_sales[order_id])
AOV           = DIVIDE([Total Revenue], [Total Orders])
```

I checked the Power BI numbers against my SQL results (revenue, orders, average order value and row counts), and they match.

## Decisions and limitations

- **The budget is my own assumption.** The dataset has no budget, so I made one: the average monthly revenue of Q4 2017 (787,349 BRL), growing 3% per month. It is a simple planning rule, not a real company budget.
- **Revenue means item price of delivered orders.** Shipping costs are kept separate, and cancelled or undelivered orders are left out.
- **I only analyse January 2017 to August 2018.** 2016 and the last months of 2018 have very few orders and would distort the trends.
- **The raw data had real problems.** 610 products had no category (I labelled them `unknown`), 2 categories had no English name (I mapped them by hand), 8 delivered orders had no delivery date, and 775 orders had no items.
- **Prices were stored as text.** Without converting them, `MAX(price)` returned 999.99 instead of the real 6,735. That one taught me to check data types before trusting any result.

## What I learned

- Always check the data before analysing it. A big part of the work was finding and fixing problems in the raw data, before any chart.
- A star schema makes everything after it easier: the SQL, the Excel file and the Power BI model all use the same clean tables.
- Look at the monthly numbers, not only the total. The budget analysis looked fine in total and showed a clear problem month by month.

## Run it yourself

1. Download the [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle into `data/raw/` (the raw files are not in this repo because of their size).
2. Build the database and the model:
   ```bash
   sqlite3 data/olist.db < sql/00_load_raw_data.sql
   sqlite3 data/olist.db < sql/03_clean_data.sql
   sqlite3 data/olist.db < sql/04_data_model.sql
   sqlite3 data/olist.db < sql/06_export_for_powerbi.sql
   ```
3. Open `excel/budget_2018.xlsx` in Excel and `powerbi/ecommerce_dashboard.pbix` in Power BI Desktop (Windows).

## What I would add next

- A budget vs actual page directly in Power BI.
- A revenue map by state and a one-page management summary.
- Automating the monthly report with Python.

**Tools:** SQLite, DB Browser for SQLite, VS Code, Excel, Power BI Desktop, Git

---

Imran Khan · M.Sc. Web & Data Science, Universität Koblenz · [GitHub](https://github.com/ImranKhan-Data)
