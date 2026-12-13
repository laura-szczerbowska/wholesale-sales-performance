<div align="right">
  <strong>English</strong> | <a href="./README.pl.md">Polski</a>
</div>

# Sales & Customer Performance Dashboard - Wholesale Distributor (Power BI)

**Project focus:** Data cleaning, star schema and DAX time intelligence, margin analysis by category and branch, customer concentration risk (Top 10 = 57% of revenue)

> **Data notice:** All data in this project is synthetic. It imitates a sales export from the ERP system of a building and garden wholesaler (invoices, corrections and typical data quality issues) and was created for portfolio purposes only.

<br>

## Business Context & Project Goal

A wholesaler with five branches across Poland wants one place to monitor sales performance: how this year compares to last year, which branches, customers and products drive revenue, and where margin is being lost.

**Project goal:**
Build an end-to-end Power BI report on raw ERP-style data: clean the data in Power Query, design a star schema data model, create DAX measures (margin, year-over-year comparison, Top N share, corrections) and present the results in a two-page dashboard for management.

**Business questions:**
1. How does revenue in 2026 compare to the same period of 2025?
2. Which branches and customer segments generate the most revenue and margin?
3. How concentrated is revenue among the largest customers?
4. Which products and categories combine high revenue with high margin?
5. How large are invoices and corrections (returns)?

<br>

## Power BI Dashboard

### Page 1 - Sales & Customers Overview


<img width="1372" height="775" alt="dashboard" src="https://github.com/user-attachments/assets/5ca9f5d1-5ff0-4f5c-baab-5330d4c82781" />


<br>


- **KPI Cards:** Invoice Count, Revenue, Margin %, Top 10 Share % and YoY Change %.
- **Revenue & Margin by Branch:** Bar chart comparing the five branches.
- **Revenue by Customer Segment:** Donut chart with each segment's share of revenue.
- **Monthly Revenue vs. Last Year:** Line chart comparing 2026 with 2025, month by month.
- **Top 10 Customers by Revenue:** Table with revenue, margin, margin %, average discount and segment.
- **Slicers:** Year and Branch.


<br>


### Page 2 - Products & Categories


<img width="1557" height="872" alt="dashboard1" src="https://github.com/user-attachments/assets/f052c091-b6c4-4310-b684-426363428122" />


<br>



- **KPI Cards:** Margin %, Avg Invoice Value and Avg Correction Value.
- **Revenue vs. Margin % by Product:** Scatter chart with average lines splitting products into four quadrants, colored by category.
- **Report page tooltip:** Hovering over a product shows its monthly revenue.
- **Avg Invoice Value by Customer Segment:** Bar chart.
- **Top 10 Product Performance:** Table with category, margin, margin % and revenue.
- **Slicer:** Product.


<br>


<img width="1560" height="872" alt="tooltip" src="https://github.com/user-attachments/assets/e696d813-526c-4031-884a-711315dbc589" />


<br>


## Data Pipeline

```text
1. Source data (data/wholesale_sales_data.xlsx)
   ├── Sales: ~4,100 invoice lines (Jan 2025 – Nov 2026), incl. 25 corrections (KOR)
   ├── Products: 20 products, list price and unit cost
   ├── Customers: 20 customers with segment and branch
   └── Branches: 5 branches with region
       │
       ▼
2. Data cleaning (Power Query)
   ├── Data types: dates stored as Excel serial numbers converted to Date
   ├── Customer names: trimmed spaces and fixed inconsistent letter case
   ├── Missing product categories replaced with "No category"
   ├── Duplicate invoice lines removed
   ├── Document Type column: FV (invoice) / KOR (correction)
   └── Segment, region and category values translated to English
       │
       ▼
3. Data model (star schema)
   ├── Fact table: Sales
   ├── Dimensions: Products, Customers, Branches, Calendar (DAX, marked as date table)
   └── One-to-many relationships from dimensions to facts
       │
       ▼
4. DAX measures and dashboard
   ├── Revenue, Cost, Margin, Margin %
   ├── Revenue LY, YoY Change %, Revenue YTD
   ├── Top 10 Share %, Invoice Count, Avg Invoice Value
   └── Correction Count, Correction Value, Correction Share %
```

<br>

## Data Preparation Decisions

- **Corrections were kept, not deleted.** Correction lines have negative quantities, so revenue is automatically shown net of returns. Deleting them would overstate sales, and deleting both the invoice and its correction would remove sales that actually happened (partial returns).
- **Only exact duplicates were removed.** One invoice can have several lines, so duplicates were identified across all columns, not by invoice number alone.
- **Invoice-based measures count only invoices (FV).** Corrections are measured separately, so they do not inflate the number of transactions.

<br>

## Key DAX Measures

```dax
Revenue = SUMX(Sales, Sales[Quantity] * Sales[Net Price])

Cost = SUMX(Sales, Sales[Quantity] * RELATED(Products[Unit Cost]))

Margin % = DIVIDE([Revenue] - [Cost], [Revenue])

Revenue LY = CALCULATE([Revenue], SAMEPERIODLASTYEAR(Calendar[Date]))

YoY Change % = DIVIDE([Revenue] - [Revenue LY], [Revenue LY])

Invoice Count = CALCULATE(DISTINCTCOUNT(Sales[Document No]), Sales[Document Type] = "FV")

Correction Value = ABS(CALCULATE([Revenue], Sales[Document Type] = "KOR"))

Revenue YTD = TOTALYTD([Revenue], Calendar[Date])

Top 10 Revenue = CALCULATE([Revenue], TOPN(10, ALL(Customers[Customer Name]), [Revenue], DESC))

Top 10 Share % = DIVIDE([Top 10 Revenue], [Revenue])

Avg Invoice Value = DIVIDE(CALCULATE([Revenue], Sales[Document Type] = "FV"), [Invoice Count])

Correction Share % = DIVIDE([Correction Value], CALCULATE([Revenue], Sales[Document Type] = "FV"))
```

<br>

## Analytical Insights

1. **Strong growth in 2026:** Revenue from January to November 2026 was 30.8% higher than in the same period of 2025. The gap widens from May onwards, with the biggest difference in August.
2. **Clear seasonality:** Sales peak between April and August, driven by garden products, and are lowest in winter.
3. **Branch performance:** Kraków generates the highest revenue (1.01M PLN), while Wrocław generates the lowest (0.42M PLN). Wrocław serves only 2 customers, but revenue per customer there (212k PLN) is above the company average, so its lower result reflects a small customer base rather than weaker customers, which points to growth potential.
4. **Customer concentration:** The 10 largest customers generate 57% of revenue and have a slightly higher margin (37.1%) than the average (36.7%).
5. **Products:** Garden is the strongest category, combining the highest revenue with the highest margin (41%). Electrical products bring high revenue at a below-average margin (31%), and safety equipment has the lowest margin (30%).
6. **Discounts are under control:** The average discount is 4–6% across all branches and segments, and margin stays stable at 36–37%. The highest discount is in Gdańsk (6.1%), which is worth monitoring.
7. **Corrections are marginal:** Returns account for about 0.3% of sales and do not materially affect the results.

<br>

## Repository Structure

```text
wholesale-sales-performance/
├── data/
│   └── wholesale_sales_data.xlsx     # Synthetic ERP-style sales export
├── images/                              # Dashboard screenshots
├── sales_customer_dashboard.pbix        # Power BI report
├── README.md                            # English documentation
└── README.pl.md                         # Polish documentation
```

<br>

## Getting Started

Clone the repository
```
git clone https://github.com/laura-szczerbowska/wholesale-sales-performance.git
cd wholesale-sales-performance
```

Open the Power BI report
```
Open sales_customer_dashboard.pbix in Power BI Desktop.
The data model is embedded, so the report works immediately (slicers, cross-filtering, tooltips).
To reload the data, point the Power Query source to data/wholesale_sales_data.xlsx.
```

<br>

## Tech Stack
* **Data preparation:** Power Query
* **Data modeling:** Star schema, DAX calculated table (calendar)
* **Calculations:** DAX (time intelligence, CALCULATE, SUMX, RELATED, TOPN)
* **Visualization:** Power BI Desktop
* **Version control:** Git / GitHub
