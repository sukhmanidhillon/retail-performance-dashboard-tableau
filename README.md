# Retail Performance Dashboard (Tableau)

**Interactive 5-page Tableau dashboard analyzing ~100K real e-commerce orders**

🔗 **[Live dashboard on Tableau Public](https://public.tableau.com/app/profile/sukhmani.dhillon/viz/RetailPerformanceDashboard-Olist/1ExecutiveOverview)** · 📊 Companion: **[SQL analysis repo](https://github.com/sukhmanidhillon/retail-vendor-sql-analysis)**

**Author:** Sukhmani (Mani) Dhillon — Buyer / Category Analytics Manager, WHSmith North America

---

## Why this project

I manage a national candy category across 110+ airport stores. The questions I answer at work — where is revenue concentrated, which categories carry margin drag, which vendors actually matter, what breaks retention — are the same questions this dashboard answers against a public dataset.

This is the visual companion to my [SQL analysis repo](https://github.com/sukhmanidhillon/retail-vendor-sql-analysis). Same dataset, same seven analyses, now interactive. The SQL shows the logic; the dashboard shows the answer.

---

## Dataset

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) — ~100,000 orders from a Brazilian online marketplace, 2016–2018, across 9 CSV files.

**Scope disclosed on every page:** Jan 2017 – Aug 2018. The dataset includes a handful of orders outside that window; trimming to full months keeps the monthly trend honest. Headline totals therefore differ by a fraction of a percent from queries run against the untrimmed file — a disclosed scope difference, not a discrepancy.

---

## Data model

Seven tables related at the **order-items grain** — one row per item per order, carrying `price` and `freight_value`. Everything else describes it.

```
Category Translation — Products ──┐
                                  ├── ORDER ITEMS — Sellers
Customers — Orders ───────────────┤
Reviews ────┘ (via Orders)
```

| Table | Related to | On field |
|---|---|---|
| Orders | Order Items | Order Id |
| Products | Order Items | Product Id |
| Sellers | Order Items | Seller Id |
| Category Translation | Products | Product Category Name |
| Customers | Orders | Customer Id |
| Reviews | Orders | Order Id |

Three decisions worth stating:

- **Relationships, not flat joins.** Relationships resolve at query time at the correct level of detail. Some orders carry multiple reviews; a flat join would have silently duplicated revenue against them.
- **Two tables deliberately excluded.** `payments` is left out because revenue here is item price, not payment amount — including it invites double-counting on installment plans. `geolocation` is left out because Tableau geocodes Brazilian state codes natively, making a very large file unnecessary.
- **Customer identity is `customer_unique_id`, not `customer_id`.** In this dataset `customer_id` is issued per order, so using it would report a repeat rate of approximately zero. Every retention figure here uses the person, not the transaction.

---

## Key calculations

| Field | Logic | Technique |
|---|---|---|
| Revenue | `SUM(IF [Is Delivered] THEN [Price] END)` | Conditional aggregate |
| Total Orders | `COUNTD(IF [Is Delivered] THEN [Order Id] END)` | Distinct count at item grain |
| AOV | `[Revenue] / [Total Orders]` | Ratio of aggregates |
| Freight % of Price | Delivered freight ÷ delivered price | Ratio of aggregates |
| Is Late | `DATE(delivered) > DATE(estimated)` | Date truncation — see note below |
| Late Delivery Rate | Late delivered orders ÷ all delivered orders | Conditional distinct count |
| Revenue MoM % | Quick Table Calc → Percent Difference | SQL `LAG()` |
| Cumulative % of Revenue | Running Total → Percent of Total | SQL `SUM() OVER (ORDER BY …) / SUM() OVER ()` |
| Category Rank in State | `RANK([Revenue])`, Compute Using → Category | SQL `RANK() OVER (PARTITION BY state)` |
| Orders per Customer | `{FIXED [Customer Unique Id] : COUNTD(…)}` | LOD expression |
| Customer Segment | Repeat if ≥ 2 orders, else One-time | Derived dimension |
| Revenue per Customer | `[Revenue] / COUNTD([Customer Unique Id])` | Ratio of aggregates |

---

## The five pages

### 1 · Executive Overview

![Executive Overview](screenshots/01-executive-overview.png)

$13,181,027 in delivered revenue across 96,211 orders, average order value $137. November 2017 posts the single largest month at ~$988K, up 52% month over month — Black Friday, followed by a 27% December give-back.

The data spans 2017 and part of 2018, so a full-year YoY comparison isn't honestly available. Stating that is more useful than manufacturing a number.

### 2 · Category Performance

![Category Performance](screenshots/02-category-performance.png)

Revenue rank and basket-value rank are nearly inverted. health_beauty and watches_gifts lead revenue at ~$1.2M each, while the highest average order values sit in low-volume categories — computers at $1,236, small_appliances_home at $647.

The freight view is the one that matters commercially: office_furniture runs 25.0% freight as a share of price, furniture_decor 23.7%, housewares 23.2%, against watches_gifts at 8.4%. The categories moving the most volume are the ones carrying 20–25% freight. That's a vendor terms conversation, not a merchandising one.

### 3 · Vendor Concentration

![Vendor Pareto](screenshots/03-vendor-pareto.png)

Roughly 536 sellers — about 18% of the active base — generate 80% of revenue. The remaining 2,400+ sellers contribute the final fifth.

**On the denominator:** the seller master file holds ~3,000 records, and 3,068 sellers have at least one order inside the reporting window, but only **2,945** ever had a delivered order. The chart is titled on active sellers rather than registered ones, because a concentration statistic means something different depending on which denominator you use.

### 4 · Regional Performance

![Regional Performance](screenshots/04-regional.png)

São Paulo drives the largest share of national revenue, but the #1 category shifts by market: bed_bath_table in SP ($472K), watches_gifts in RJ ($173K), health_beauty in MG ($154K), sports_leisure across the southern states.

Getting this right required ranking *within* each state rather than globally — Tableau's Top N filter computes across the whole view, which returns the national #1 repeated 27 times. The fix is a rank calculation partitioned by state. It's the difference between knowing what sells nationally and knowing what to put on the shelf in Recife.

### 5 · Delivery & Retention

![Delivery and Retention](screenshots/05-delivery-retention.png)

6.8% of delivered orders arrive after the promised date. Those orders average **2.27 stars** against **4.29** for on-time deliveries, and 62.4% of them draw a 1–2 star review versus 9.3% of on-time orders — a late delivery is roughly six times more likely to produce a bad review.

Repeat customers are worth ~$260 against ~$138 for one-time customers, at a repeat rate near 3%. Delivery reliability isn't a logistics metric here; it's the most controllable retention lever available.

**A correction worth documenting:** my first pass returned an 8.1% late rate. The cause was comparing a delivery *timestamp* against an estimated delivery *date* stored at midnight — every same-day-as-promised delivery was being flagged late. Truncating both sides to date brought it to 6.8%. "Delivered after the day we promised" is what a customer experiences; "delivered after midnight of the promised day" is an artifact of how the field is stored.

---

## Tools

Tableau Public — relational data model, LOD expressions, table calculations, Pareto with dual-axis and secondary calculation, per-partition ranking, custom tooltips, filled maps with fixed geocoding.

---

## What I'd do differently

- **Automate the ETL.** The CSVs connect directly; a production version would land them in a warehouse and schedule refreshes rather than depending on local file paths.
- **Add a cohort view.** Repeat rate near 3% is low enough to be worth splitting by acquisition month to see whether it's improving.
- **Push the freight analysis further.** Freight as a share of price flags the problem, but pairing it with product weight and dimensions would separate "heavy item" from "bad shipping terms."

---

## About me

Sukhmani (Mani) Dhillon — Buyer / Category Analytics Manager at WHSmith North America, managing a national candy category across 110+ US and Canada airport stores. B.S. Business Analytics, Kelley School of Business. M.S. Computer Science (ML & AI), WGU, expected December 2026.

📧 manidhillonoffice@gmail.com · 💼 [LinkedIn](https://linkedin.com/in/sukhmani-dhillon-ksb) · 💻 [GitHub](https://github.com/sukhmanidhillon)
