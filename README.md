# Task 4: Dashboard Design

**Internship:** Data Analyst Internship — Elevate Labs  
**Tool used:** Power BI Desktop

## Objective

Design an interactive dashboard for business stakeholders that informs business decisions using a financial sales dataset. The dashboard focuses on KPIs, time-series trends, and drill-down analysis across regions, categories, and customer segments.

## Dataset

**Financial Sales Data (2022–2024)** — a sales/financial dataset containing 1500 transactions across product categories, regions, sales channels, and customer segments.

| Column | Description |
|---|---|
| Transaction_ID | Unique transaction identifier |
| Date / Year / Month / Quarter | Time dimensions for trend analysis |
| Region / Country | Geographic breakdown |
| Sales_Channel | Online, Retail Store, Wholesale, Direct Sales |
| Customer_Segment | Enterprise, SMB, Consumer, Government |
| Category / Product | Product classification |
| Units_Sold / Unit_Price | Volume and pricing info |
| Revenue | Total transaction value |
| Cost | Cost of goods sold |
| Profit | Revenue minus Cost |
| Profit_Margin_% | Profitability as a percentage |
| YoY_Growth_% | Year-on-year growth percentage |

## Dashboard Structure

The dashboard has **2 pages**:

---

### Page 1: Sales Performance Dashboard (Executive Summary)

**KPI Cards (top row):**
- Total Revenue
- Total Profit
- Average Profit Margin %
- Average YoY Growth %

**Visuals:**
- **Revenue Trend (Quarterly)** — Line chart showing revenue trends across quarters (2022–2024), broken down by category
- **Revenue by Sales Channel** — Donut chart showing proportion of revenue across Online, Retail Store, Wholesale, and Direct Sales
- **Revenue by Category** — Horizontal bar chart comparing Electronics, Home & Living, Sports, and Clothing

**Slicers (interactive filters):**
- Country
- Sales Channel
- Category
- Year
- Region

---

### Page 2: Deep Dive Analysis

**Visuals:**
- **Region-wise Revenue & Profit** — Clustered bar chart comparing Revenue and Profit side by side for each region (North, South, East, West)
- **Customer Segment Breakdown** — Donut chart showing revenue share by Enterprise, SMB, Consumer, and Government segments
- **Top 10 Products by Revenue** — Horizontal bar chart (Top N filter applied) showing highest revenue-generating products, sorted descending
- **YoY Growth Trend by Category** — Line chart showing average growth % from 2022 to 2024, with separate lines per category


## Key Business Insights

- **Electronics dominates revenue** across all regions and channels, contributing the highest share of total revenue
- **Clothing has the highest average profit margin %** despite lower total revenue — pricing efficiency is strong in this category
- **Online channel leads in revenue volume**, but Wholesale has higher average transaction value
- **YoY Growth is consistently increasing** (2022 → 2023 → 2024), indicating healthy business expansion
- **Enterprise and SMB segments** are the top revenue contributors — B2B focus is more profitable than Consumer segment

## Design Choices

- **2-page layout**: Page 1 for high-level executive view, Page 2 for detailed drill-down — follows standard business dashboard design
- **Slicers on both pages** for full interactivity — stakeholders can filter by Year, Region, Category, Channel without changing the report
- **KPI cards at top** — ensures key numbers are visible immediately without scrolling
- **Consistent dark theme** — professional appearance, reduces eye strain in presentation settings
- **Donut charts for proportions**, **bar charts for comparisons**, **line charts for trends** — right chart for the right data type

## Files in this Repository

| File | Description |
|---|---|
| `financial_sales_data.csv` | Source dataset (1500 rows, 18 columns) |
| `finance_dashboard.pbix` | Power BI dashboard file (2 pages, interactive) |
| `screenshots/` | Screenshots of both dashboard pages |
| `README.md` | This file |

## Tools Used

- **Power BI Desktop** — dashboard building, slicers, conditional formatting, multi-page navigation

## What I Learned

- How to design a **multi-page interactive dashboard** with navigation between pages
- How to use **slicers** to make dashboards dynamic and stakeholder-friendly
- Difference between an **executive summary page** (high-level KPIs) and a **deep dive page** (detailed breakdowns)
- How to apply **Top N filters** to show only most relevant data (top 10 products)
- How to choose **right KPIs** for a financial dashboard (Revenue, Profit, Margin %, Growth %)
- The importance of **consistent color themes** and layout hierarchy in professional dashboards