# E-commerce Controlling & KPI Dashboard

**SQL (SQLite) · Excel · Power BI (DAX)**

An end-to-end controlling project on real e-commerce data: raw CSV files are cleaned with SQL, modelled as a star schema, analysed with KPIs, compared against a budget in Excel, and visualised in a Power BI dashboard.

![Power BI dashboard](docs/screenshots/powerbi_dashboard.png)

---

## Business question

A management team wants to know:

1. How much revenue, how many orders and what average order value did the business make?
2. How did revenue develop month by month?
3. Which product categories and regions drive the business?
4. Is 2018 on budget, and where does it miss the plan?

## Data

- **Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle), about 100,000 orders from 2016 to 2018. Currency: Brazilian real (BRL).
- **Tables used:** orders, order items, payments, products, customers, category translation.
- The raw files are not in this repository (size and licence). Download them from Kaggle into `data/raw/` to rebuild everything.

## Approach

| Step | File | What it does |
|---|---|---|
| 1. Load | `sql/00_load_raw_data.sql` | Imports 6 raw CSV files into SQLite and checks row counts |
| 2. Explore | `sql/01_explore_data.sql` | Date range, order statuses, orders per month, first joins |
| 3. Data quality | `sql/02_data_quality_checks.sql` | Duplicates, missing delivery dates, products without category, orders without items, missing translations |
| 4. Clean | `sql/03_clean_data.sql` | Correct data types (`CAST`), empty strings to NULL (`NULLIF`), English category names (`COALESCE`, `CASE`) |
| 5. Model | `sql/04_data_model.sql` | Star schema: `fact_sales` + `dim_product`, `dim_customer`, `dim_date` (delivered orders only) |
| 6. KPIs | `sql/05_kpis.sql` | Headline KPIs, monthly growth (`LAG`), top categories and states with share (`SUM() OVER`) |
| 7. Export | `sql/06_export_for_powerbi.sql` | Writes the 4 model tables to CSV for Power BI |
| 8. Budget | `excel/budget_2018.xlsx` | Budget vs actual 2018 with `SUMIFS`, variance and achievement %, conditional formatting |
| 9. Dashboard | `powerbi/ecommerce_dashboard.pbix` | Star schema relationships, DAX measures, KPI cards, trend, top 10 categories, date filter |

### Data model (Power BI)

![Star schema in Power BI](docs/screenshots/powerbi_star_schema.png)

One fact table (`fact_sales`, 110,197 order items) with many-to-one relationships to products, customers and dates.

### DAX measures

```DAX
Total Revenue = SUM(fact_sales[revenue])
Total Orders  = DISTINCTCOUNT(fact_sales[order_id])
AOV           = DIVIDE([Total Revenue], [Total Orders])
```

## Key results (Jan 2017 to Aug 2018, delivered orders)

| KPI | Value |
|---|---|
| Revenue | 13.18 M BRL |
| Orders | 96,211 |
| Average order value | 137.0 BRL |
| Customers | 93,104 |

The Power BI results match the SQL results exactly (revenue, orders, AOV and row counts were checked against each other).

**Findings**

- **Strong growth in 2017, flat in 2018.** Revenue grew through 2017 and peaked in November 2017 (+52% vs October, most likely Black Friday). In 2018 it stayed between about 0.83 M and 0.98 M per month.
- **Broad category mix.** The largest category, `health_beauty`, makes up only about 9% of revenue. No single category dominates.
- **Strong regional concentration.** São Paulo (SP) alone brings 38% of revenue; SP, RJ and MG together about 63%.

### Budget vs actual 2018

![Budget vs actual 2018](docs/screenshots/budget_vs_actual_2018.png)

- **Year to date the business is on budget:** 7.22 M actual vs 7.21 M budget (100.1%).
- **But the monthly view shows a trend break:** January to May are at or above plan; from June revenue falls below budget and the gap grows (91%, 90%, 84%).
- **Interpretation:** the total hides that growth has stalled since June. That's the kind of early warning a single year-to-date number would miss.

*The chart above shows the results of the Excel file `excel/budget_2018.xlsx`, drawn as a chart for this README.*

## Data decisions and limitations

I want to be transparent about these choices:

- **The budget is my own assumption, not company data.** The dataset has no budget, so I built one: the average monthly revenue of Q4 2017 (787,349 BRL), growing 3% per month. It is a simple, explainable planning rule, not a forecast.
- **Revenue = item price** of **delivered** orders only. Freight is kept separately and not counted as revenue. Cancelled or undelivered orders are excluded.
- **Analysis period 2017-01 to 2018-08.** 2016 and September/October 2018 have very few orders and would distort monthly trends.
- **Data quality findings:** 610 products had no category (labelled `unknown`), 2 categories had no English translation (mapped by hand), 8 delivered orders had no delivery date, and 775 orders had no items.
- **Prices were stored as text** in the raw data. Without `CAST`, `MAX(price)` returned 999.99 instead of the real 6,735. This is why the cleaning step converts every number explicitly.

## How to run

```bash
# 1. Download the Olist dataset from Kaggle into data/raw/
# 2. Build the database and model
sqlite3 data/olist.db < sql/00_load_raw_data.sql
sqlite3 data/olist.db < sql/03_clean_data.sql
sqlite3 data/olist.db < sql/04_data_model.sql
sqlite3 data/olist.db < sql/06_export_for_powerbi.sql
# 3. Open powerbi/ecommerce_dashboard.pbix in Power BI Desktop (Windows)
```

## Tools

SQLite · DB Browser for SQLite · VS Code · Microsoft Excel · Power BI Desktop · Git/GitHub

## Next steps

- Add the budget vs actual page to Power BI (Budget, Variance, Achievement % measures).
- Add a revenue by state chart and a management summary page.

---

*Imran Khan · M.Sc. Web & Data Science, Universität Koblenz*
