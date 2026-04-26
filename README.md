🛍️ Customer Behavior Analysis

> A full-stack data analysis project examining shopping patterns, demographics, and purchase behavior across **3,900 customers** and **18 variables** — using Python, SQL, and Power BI.

---

## 📁 Repository Structure

```
customer-behavior-analysis/
│
├── 📊  Customer_Behavior_Analysis_Report.pdf   # Full written report with findings
├── 📽️  Customer_Behavior_Analysis.pptx         # Business presentation (11 slides)
├── 🗄️  customer_analysis.sql                   # SQL queries for segmentation & KPIs
├── 📓  customer_analysis.ipynb                 # Python (Pandas) analysis notebook
├── 📂  shopping_trends.csv                     # Raw dataset (3,900 records)
├── 📈  Customer_Behavior_Dashboard.pbix        # Power BI interactive dashboard
└── 📄  README.md
```

---

## 📌 Project Overview

This project performs a comprehensive end-to-end analysis of a retail customer dataset to uncover actionable business insights. It covers the full analytics pipeline — from raw data exploration to executive-level presentation.

**Key questions answered:**
- Who are our customers, and how do they spend?
- Which product categories and seasons drive the most revenue?
- How loyal is our customer base, and who is at risk of churn?
- Are discounts actually increasing basket size?
- What growth opportunities exist in subscriptions and outerwear?

---

## 📊 Dataset Summary

| Attribute | Details |
|---|---|
| Total Records | 3,900 customers |
| Variables | 18 (demographics, purchases, ratings, shipping, payments) |
| Age Range | 18 – 70 years (Mean: 44.07) |
| Purchase Range | $20 – $100 (Mean: $59.76) |
| Geography | All 50 U.S. States |
| Gender Split | Male 68% / Female 32% |
| Product Categories | Clothing, Accessories, Footwear, Outerwear |

---

## 🔑 Key Findings

| KPI | Value |
|---|---|
| Total Revenue | $233,081 |
| Avg. Purchase Value | $59.76 |
| Avg. Review Rating | 3.75 / 5.0 |
| Loyal Customers (>10 purchases) | 79.9% (3,116) |
| Active Subscribers | 27% (1,053) |
| Top Revenue State | Montana ($5,784) |
| Highest Spend Season | Fall ($61.56 avg) |
| Top Category by Volume | Clothing (1,737 transactions) |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Python (Pandas)** | Data cleaning, EDA, aggregations |
| **SQL** | Segmentation, window functions, CTEs |
| **Power BI** | Interactive dashboard & visual storytelling |
| **PowerPoint** | Business presentation for stakeholders |

---

## 🗄️ SQL Highlights (`customer_analysis.sql`)

- **Loyalty Segmentation** using CTEs — classifies customers into New / Returning / Loyal tiers
- **Top Products per Category** using `ROW_NUMBER()` window function partitioned by category
- **Subscription vs. Non-Subscription Revenue** comparison
- **Discount Impact Analysis** — average purchase value with and without discounts
- **Seasonal Revenue Aggregation** — avg. spend and transaction count by season
- **Geographic Revenue Ranking** — top 10 states by cumulative revenue

---

## 🐍 Python Notebook (`customer_analysis.ipynb`)

**Sections covered:**
1. Data loading & initial inspection
2. Null handling and data type validation
3. Gender & age group distribution analysis
4. Category performance (transactions, revenue, avg. spend)
5. Loyalty tier classification
6. Seasonal trend analysis
7. Discount usage and impact
8. Payment method & shipping preference distribution
9. Review rating analysis by category and product
10. Correlation analysis and key takeaways

---

## 📈 Power BI Dashboard (`Customer_Behavior_Dashboard.pbix`)

The dashboard includes interactive visuals for:
- Revenue KPIs at a glance
- Gender & age demographic breakdowns
- Category performance comparison
- Loyalty tier distribution
- Subscription vs. non-subscription analysis
- Seasonal revenue trends
- Geographic revenue heatmap (U.S. states)
- Payment method & shipping preference distributions

> Requires **Power BI Desktop** to open the `.pbix` file.

---

## 💡 Strategic Recommendations

1. **Subscription Growth Initiative** — 73% of customers are unsubscribed, including 2,518 repeat buyers. Target high-frequency shoppers with exclusive perks to drive conversions.

2. **Fall Seasonal Marketing** — Fall generates the highest avg. spend ($61.56). Amplify campaigns and launch curated collections ahead of peak season.

3. **Clothing Quality Audit** — Despite being the top category by volume, Clothing has the lowest rating (3.72). A quality review of Blouse, Pants, and Shirt SKUs is recommended.

4. **Discount Strategy Reassessment** — Discounted purchases yield *lower* avg. spend ($59.28 vs $60.13). Reposition discounts as subscriber-exclusive rewards to protect margins.

5. **Outerwear Category Expansion** — Lowest volume (324 transactions) and lowest avg. spend ($57.17). Targeted Winter/Fall campaigns and expanded SKU range can unlock growth.

---

## 🚀 How to Run

**Python Notebook:**
```bash
pip install pandas matplotlib seaborn jupyter
jupyter notebook customer_analysis.ipynb
```

**SQL Queries:**
- Compatible with PostgreSQL, MySQL, or SQLite
- Load `shopping_trends.csv` as a table named `customer_shopping_trends`
- Run individual queries from `customer_analysis.sql`

---

## 👩‍💼 Author

**Drishti Makkar**
📅 April 26, 2026
📊 Dataset: 3,900 Customer Records | 18 Variables
🔒 Classification: Internal Use Only

---

## 📄 License

This project is for educational and portfolio purposes.
