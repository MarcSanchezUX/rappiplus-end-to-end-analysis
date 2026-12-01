# RappiPlus: From Data to Business Decisions (End-to-End Analysis)

> **TL;DR:** End-to-end analysis of a LATAM e-commerce service: data quality checks in Python, profitability KPIs, a SQL conversion funnel, cohort retention, an A/B test on the checkout UI, and a Power BI dashboard. The checkout redesign showed **no statistically significant lift** (p = 0.42), so the recommendation was to keep the current UI and redesign the test.

📝 *Notebook written in Spanish. Educational project (TripleTen Data Analyst Bootcamp) with practice datasets.*

## 🎯 Business problem
Leadership needed to know: Is the business profitable? Where do users drop off before purchasing? Do users come back? Did the new checkout UI improve conversion?

## 📊 Data
| Source | Content |
|---|---|
| `rappiplus_orders_raw.csv` | 25,100 orders: prices, discounts, revenue |
| `rappiplus_catalog.csv` | Product costs, categories, suppliers |
| `rappiplus_marketing_spend.csv` | 1,620 rows of spend by channel and country |
| PostgreSQL: `events`, `users`, `user_activity` | In-app behavior (funnel and retention) |
| `experiment_checkout_ui.csv` | ~10,000 users in a checkout A/B test |

## 🔧 Approach
1. **Data quality (Python/pandas):** date parsing, duplicate removal (100 duplicated orders), numeric checks.
2. **Profitability KPIs:** revenue, product cost (orders × catalog join), marketing spend, net profit, average ticket.
3. **Conversion funnel (SQL):** unique users per event with CTEs and window functions (`LAG`, `FIRST_VALUE`).
4. **Cohort retention (SQL):** monthly cohorts and weekly activity.
5. **A/B test:** two-proportion z-test on checkout conversion.
6. **Dashboard (Power BI):** executive overview of revenue, profit, marketing and conversion.

## 💡 Key findings
- **Funnel:** 80% of users who visited completed a purchase (7,796 → 6,240). The largest drop happens **between starting checkout and adding payment info** (7,208 → 6,250, −13%).
- **Checkout A/B test:** control 15.7% vs. treatment 16.3% conversion; **p = 0.42 → no significant difference**.
- **Profitability (Jan–Jun, after removing 100 duplicated orders):** revenue **$51.99M**, product cost $43.13M → gross profit **$8.86M (17.0%)**; after **$2.87M** in marketing (5.5% of revenue), net profit is **$5.99M (11.5% margin)**.
- **Revenue concentration:** one product (Laptop-Gaming-16GB) drives roughly **$43M of the $52M** (~83%), a high dependency risk.
- **Orders sold below cost:** the order-level detail shows orders whose revenue doesn't cover product cost (e.g., Blender-XL-Red), pointing to discounts that erode margin.
- **Data quality:** **$177K (6.2%) of marketing spend has no channel assigned**, so channel-level ROI is understated until it's fixed at the source.


## ✅ Recommendations
- Review discount rules on products with orders sold below unit cost.
- Diversify revenue beyond the top product to reduce concentration risk.
- Fix the missing marketing channel tagging before evaluating channel ROI.
- Focus UX work on the **payment step**, where the funnel loses the most users.
- Don't roll out the new checkout UI based on this test; define a minimum detectable effect and re-run with enough sample size.

## 🛠️ Tools
Python · pandas · SQL (PostgreSQL) · SQLAlchemy · statsmodels · Power BI

## 📁 Structure
```
├── notebooks/rappiplus_analysis.ipynb
├── images/        # dashboard screenshots
└── README.md
```

## 🖼️ Dashboard (Power BI)
**Executive overview:** KPIs, revenue by product, marketing spend by channel and monthly revenue vs. profit.

![Dashboard overview](images/dashboard_overview.png)

**Order-level detail:** profit per order with conditional formatting to flag orders sold below cost.

![Dashboard detail](images/dashboard_detail.png)

> The SQL sections ran against an educational database that isn't public; credentials were removed. CSV sections can be reproduced in Google Colab.

---
**Author:** Marcos Sánchez · [LinkedIn](https://www.linkedin.com/in/marc-sanchez-moreno/)
