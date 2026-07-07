# 📊 Superstore Sales Analysis — Performance & Growth Recommendations

A end-to-end sales data analysis project built in Excel, using the classic Superstore dataset (2014–2017) to uncover revenue trends, product/category profitability, and actionable growth recommendations for a retail business.

This project was completed as part of a data analytics internship task, simulating a real consulting engagement: clean raw sales data, analyze it, and deliver a client-ready report with clear, quantified recommendations.

---

## 🎯 Project Objective

Help a retail business answer key questions:
- Which products generate the most revenue — and which are actually profitable?
- How do sales change over time, and is there a seasonal pattern to plan around?
- Which categories and regions are most (and least) profitable?
- Where should the business focus to grow faster?

---

## 🗂️ Repository Structure

```
Superstore-Sales-Analysis/
├── raw-data/
│   └── Sample - Superstore.csv          # Original, unmodified dataset
├── cleaned-data/
│   └── Superstore_Cleaned.xlsx          # Cleaned data + helper columns (Order Year, Profit Margin, etc.)
├── dashboard/
│   └── Superstore_Dashboard.xlsx        # PivotTables + PivotCharts (Excel dashboard)
├── report/
│   └── Superstore_Analysis_Report.docx  # Client-ready written report with charts & recommendations
├── screenshots/
│   ├── revenue_trend.png
│   ├── top_products.png
│   ├── category_region.png
│   └── subcategory_furniture.png
└── README.md
```

---

## 🛠️ Tools Used

- **Microsoft Excel** — data cleaning (Text to Columns, table structuring), PivotTables, PivotCharts
- **Excel formulas** — `YEAR()`, `TEXT()`, custom Profit Margin and Shipping Delay calculations

---

## 🧹 Data Cleaning Steps

1. Converted raw CSV into a structured Excel Table
2. Checked for and confirmed no duplicate records
3. Fixed date fields (`Order Date`, `Ship Date`) that were stored as text, converting them to proper date format
4. Verified no blank/missing values across key fields (Sales, Profit, Category, Region, Customer Name)
5. Added helper columns for analysis:
   - `Order Year`, `Order Month`
   - `Profit Margin` (`Profit / Sales`)
   - `Shipping Delay` (`Ship Date − Order Date`)

---

## 📈 Key Insights

### 1. Revenue is growing — with a strong, predictable seasonal pattern
Sales spike every November/December and dip every January/February, in every year of the dataset. Each year's peak also outperforms the last — from ~$82K (Nov 2014) to nearly $120K (Nov 2017).

![Revenue Trend](screenshots/revenue_trend.png)

**Recommendation:** Build inventory and marketing spend ahead of Q4; plan for the predictable Q1 slowdown.

---

### 2. High revenue ≠ high profit
Several of the top 10 best-selling products by revenue are actually losing money — including the **Cisco TelePresence System EX90** and two **GBC DocuBind** binding machines — while the **Canon imageCLASS 2200 Advanced Copier** is both the top seller and most profitable product.

![Top Products](screenshots/top_products.png)

**Recommendation:** Audit discount depth and shipping/return costs on these underperforming top-sellers.

---

### 3. Furniture is dragging down company-wide profitability
Every single Furniture region underperforms the company average margin of 12.47%, with **Furniture-Central actually losing money** (-1.75% margin). Office Supplies-West (23.84%) and Technology-Central (19.78%) are the strongest profit engines in the business.

![Category and Region](screenshots/category_region.png)

**Recommendation:** Shift marketing and inventory investment toward Office Supplies-West and Technology; launch a cost/discount review for Furniture-Central.

---

### 4. Root cause found: Tables is the single biggest profit leak
Drilling into Furniture sub-categories pinpoints the exact problem: **Tables lost $17,725 on $206,966 of sales (-8.56% margin)** — the largest loss of any product line in the business. Meanwhile, **Furnishings quietly earns a healthy 14.24% margin** and is currently under-promoted.

![Sub-Category Drilldown](screenshots/subcategory_furniture.png)

**Recommendation:** Prioritize a supplier/cost audit on Tables — even reaching a modest 5% margin would add an estimated **$27,000** in annual profit. Increase visibility for Furnishings.

---

## ✅ Summary of Recommendations

| Priority | Action | Estimated Impact |
|---|---|---|
| 1 | Audit supplier cost, freight, and discounting on **Tables** | +$25K–$30K/year |
| 2 | Review discounting on unprofitable top-sellers (Cisco TelePresence, GBC DocuBind) | Reduce margin leakage |
| 3 | Reallocate marketing/inventory investment to Office Supplies-West & Technology | Growth on proven winners |
| 4 | Increase promotion of Furnishings (profitable, underexposed) | Capture hidden upside |
| 5 | Plan inventory & cash flow around Nov/Dec peak and Jan/Feb trough | Better cash flow management |

---

## 📄 Full Report

The complete client-ready report — with executive summary, all charts, data tables, and detailed recommendations — is available here:
👉 [`report/Superstore_Analysis_Report.docx`](report/Superstore_Analysis_Report.docx)

---

## 🧠 What I Learned

- How to clean and structure raw transactional data for analysis in Excel
- Building multi-level PivotTables (Category → Region → Sub-Category) to drill from a symptom down to a root cause
- Why revenue alone is a misleading KPI, and why profit margin should always be examined alongside it
- How to turn raw numbers into a business narrative: observation → why it matters → recommendation
- Packaging analysis into a report that's usable by a non-technical business stakeholder

---

## 📬 Connect

If you're a business owner, startup founder, or fellow analyst and want to discuss this project or a similar analysis for your own data, feel free to reach out on [LinkedIn](#).

*Dataset source: [Superstore Sales Dataset (Kaggle)](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)*
