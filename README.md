# Pizza Sales Analysis with SQL Server & Power BI

**English** | [Español](README.es.md)

![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-CSV%20source-217346?logo=microsoftexcel&logoColor=white)

**Live demo:** [Open the interactive Pizza Sales dashboard](https://edwinmejiamarin.github.io/pizza-sales-sql-server-powerbi/) — demand by month/day/hour, category and size mix, top pizzas (static GitHub Pages demo, no install required).

![Pizza sales dashboard](image.png)

A 2015 sales analysis of a pizza chain using **SQL Server** for exploration and **Power BI** for an executive dashboard. The project answers practical questions: how much did we sell, what do customers order, and when is the store busiest?

---

## Business problem & KPIs

A pizza shop needs to plan staffing, prep and menu focus. The analysis tracks:

| KPI | Why it matters |
|---|---|
| Revenue, orders, pizzas sold, AOV | Overall demand and ticket size |
| Pizzas per order | Basket size and prep load |
| Revenue share by category and size | Menu mix and pricing |
| Orders by weekday, month and hour | Staffing and prep scheduling |
| Top / bottom pizzas and ingredients | Menu rationalisation and inventory |

**Data:** one table (`pizza_sales.csv`), 12 columns, **48,620 order lines**, **21,350 orders**, **49,574 pizzas**, 2015-01-01 to 2015-12-31.

---

## Results at a glance

*Metrics below are recomputed from the committed `pizza_sales.csv`.*

| Metric | Verified value |
|---|---:|
| Total revenue | **$817,860.05** |
| Orders | **21,350** |
| Pizzas sold | **49,574** |
| Average order value | **$38.31** |
| Pizzas per order | **2.32** |
| Peak day | **Friday — 3,538 orders** (lowest: Sunday 2,624) |
| Peak month | **July — 1,935 orders** (lowest: October 1,646, +17.6%) |
| Peak hours | **12:00–13:00** (2,520 / 2,455 orders) and **17:00–19:00** (2,336 / 2,399 / 2,009) |
| Top pizza by revenue | **The Thai Chicken Pizza — $43,434.25** |
| Revenue concentration | **22 of 32 pizzas = 80% of revenue**; top 5 = 24.5% |

> **Data-quality note:** the Power BI screenshot and `Results.txt` currently show **$883,760.30** revenue and **$41.39** AOV, and some category/size percentages that do not reconcile with the committed CSV (**$817,860.05** / **$38.31**). The dashboard and SQL output should be refreshed from the CSV; the verified figures above come from `pizza_sales.csv`. For example, Results.txt reports Classic at 32.36% of revenue, while the CSV gives 26.91% (Classic's *quantity* of 14,888 does match the CSV).

### Menu mix (verified)

| Category | Revenue | Share | Pizzas | Avg unit price |
|---|---:|---:|---:|---:|
| Classic | $220,053.10 | **26.91%** | 14,888 | $14.80 |
| Supreme | $208,197.00 | 25.46% | 11,987 | $17.36 |
| Chicken | $195,919.50 | 23.96% | 11,050 | **$17.71** |
| Veggie | $193,690.45 | 23.68% | 11,649 | $16.61 |

| Size | Revenue | Share | Pizzas |
|---|---:|---:|---:|
| Large (L) | $375,318.70 | **45.89%** | 18,956 |
| Medium (M) | $249,382.25 | 30.49% | 15,635 |
| Small (S) | $178,076.50 | 21.77% | 14,403 |
| XL | $14,076.00 | 1.72% | 552 |
| XXL | $1,006.60 | 0.12% | 28 |

**Findings:**

- **Revenue is balanced across categories**, but **Classic** leads volume at a lower average price; **Chicken** and **Supreme** earn more per pizza.
- **Large and Medium sizes generate 76.4% of revenue**; XL and XXL together are under 2%.
- **Top 5 pizzas** are all Chicken/Classic/Supreme variants: Thai Chicken, Barbecue Chicken, California Chicken, Classic Deluxe and Spicy Italian. The **Brie Carre Pizza** is the lowest-revenue pizza ($11,588.50).
- **Most-used ingredients (by quantity sold):** Garlic (27,913), Tomatoes (27,052), Red Onions (19,834), Red Peppers (16,562), Mozzarella Cheese (10,569), Pepperoni (10,540).
- Demand peaks at **lunch and dinner**; late night is almost empty (23:00 has 28 orders; 09:00 has 1).

---

## Recommendations

1. **Schedule staff and prep for lunch (12:00–13:00) and dinner (17:00–19:00) peaks**, especially Friday; reduce Sunday staffing to match the lowest demand.
2. **Keep high-rotation ingredients ready** (garlic, tomatoes, red onions, red peppers, mozzarella, pepperoni) and monitor waste; these drive most pizzas sold.
3. **Feature Large and Medium pizzas** (76% of revenue) and promote **Chicken/Supreme** for higher ticket while keeping **Classic** for volume.
4. **Rationalise the long tail:** 22 of 32 pizzas drive 80% of revenue; review or bundle the bottom performers (Brie Carre, Green Garden, Spinach Supreme, Mediterranean, Spinach Pesto).
5. **Smooth seasonal dips** (October, September, February) with promotions and **refresh the Power BI model** from the verified CSV so KPI cards and category/size shares reconcile.

---

## SQL Server analysis

[`PizzaDB-SQL+PowerBI+Excel/SQLQuery.sql`](PizzaDB-SQL+PowerBI+Excel/SQLQuery.sql) contains 15+ queries in two sections:

- **Section A — core KPIs:** revenue, AOV, pizzas sold, orders, pizzas per order, share by category and size, top/bottom 5 pizzas by revenue, quantity and orders.
- **Section B — own questions:**

| # | Question | Technique |
|---|---|---|
| B1 | Orders by weekday (Monday–Sunday) | `CHOOSE` for language-independent day numbers |
| B2 | Monthly orders and revenue | grouping and correct month ordering |
| B3 | Orders by hour | `DATEPART` |
| B4 | Top 3 pizzas by revenue per category | CTE + `RANK() OVER (PARTITION BY ...)` |
| B5 | Month-over-month revenue growth | `LAG` |
| B6 | YTD cumulative revenue | `SUM() OVER` |
| B7 | How many pizzas make 80% of revenue? | Pareto with window functions |
| B8 | Peak hour per weekday | `ROW_NUMBER() OVER (PARTITION BY ...)` |
| B9 | Distribution of pizzas per order | CTE and percentage distribution |
| B10 | Most frequent ingredients | `STRING_SPLIT` + `CROSS APPLY` |

---

## Repository structure

```text
pizza-sales-sql-server-powerbi/
├── Dashboard/
│   └── PizzaDB.pbix
├── PizzaDB-SQL+PowerBI+Excel/
│   ├── pizza_sales.csv
│   ├── SQLQuery.sql
│   └── Results.txt
├── image.png
└── README.md
```

## How to reproduce

1. Create a `PizzaDB` database in SQL Server and import `PizzaDB-SQL+PowerBI+Excel/pizza_sales.csv` as table `pizza_sales` (SSMS → right-click database → *Tasks → Import Flat File*). Ensure `order_date` is imported as a date, not text.
2. Run [`PizzaDB-SQL+PowerBI+Excel/SQLQuery.sql`](PizzaDB-SQL+PowerBI+Excel/SQLQuery.sql) in SSMS section by section.
3. Open [`Dashboard/PizzaDB.pbix`](Dashboard/PizzaDB.pbix) in Power BI Desktop; if needed, update the data-source path and refresh.

## Limitations & next steps

- Only **one year** (2015) of data, so year-over-year growth cannot be measured.
- **No customer IDs**, costs, marketing spend or order channel; repeat purchase and true profit cannot be analysed.
- The current dashboard/Results.txt contains legacy figures that differ from the CSV; **refreshing the PBIX and re-running the SQL** from the verified CSV is the first next step.
- Next steps: a second dashboard page with a day × hour heatmap, Pareto curve, top 3 per category and ingredient analysis; a demand forecast; and margin analysis once cost data exists.

## Author

**Edwin Mejía** — [@EdwinMejiaMarin](https://github.com/EdwinMejiaMarin) · [LinkedIn](https://www.linkedin.com/in/edwin-andres-mejia-marin-6a3646368/) · edwinandresmejiamarin@gmail.com
