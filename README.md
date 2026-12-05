# End-to-End Retail Sales & Profitability Analytics (Power BI)

An end-to-end Business Intelligence and Data Analytics solution transforming raw, unstructured retail sales tables into a clean **Star Schema** data model and an interactive **2-page Power BI executive dashboard**.

🔗 **[View Live Interactive Dashboard on Power BI Service](https://app.powerbi.com/view?r=eyJrIjoiYTgwNzFjYzQtYzU3MS00Zjc4LTliOGYtZjg1NjY1MzdkMGVkIiwidCI6IjJiYjZlNWJjLWMxMDktNDdmYi05NDMzLWMxYzZmNGZhMzNmZiIsImMiOjl9)**

---

## 📊 Dashboard Preview

### Page 1: Retail Sales & Profitability Overview
Tracks executive KPIs (`81.23M` Total Revenue, `39.35M` Total Cost, `41.88M` Total Profit, `51.56%` Profit Margin, `1.26M` Total Qty Sold), multi-year & monthly seasonality trends, category profitability, top-performing products, and regional performance across cities.

![Overview Dashboard](1_Sales_Profitability_Analysis.png)

### Page 2: Product Risk & Team Performance
Diagnoses unit economics (`$1.98K` Avg Order Value, `30.86` Avg Qty/Order, `1.74M` Avg Profit/Customer), flags low-margin SKUs (`38` out of `100` products) via a **Product Profitability Matrix (Scatter Chart)**, highlights top profit-generating customers, evaluates sales representative performance, and compares revenue across gender and product categories.

![Product Risk & Team Performance Dashboard](2_Sales_Profitability_Analysis.png)

---

## 🛠️ Tech Stack & Core Skills
- **ETL & Data Cleaning:** Power Query (M Language)
- **Data Modeling:** Dimensional Modeling (Star Schema: `Fact_Sales`, `Dim_Products`, `Dim_Customers`, `Dim_Date`)
- **Business Logic & KPIs:** DAX (Revenue, Cost, Profit, Margin Segmentation, Customer & Order Unit Economics)
- **Data Visualization:** Microsoft Power BI (Corporate Minimalist UI, Synced Slicers, Clear All Filters Bookmark, Scatter Matrix, Conditional Data Bars)

---

## 🔄 Phase 1: Data Cleaning & ETL (Power Query)
Raw transactional and lookup tables contained formatting inconsistencies, extra spaces, mixed casing, data type mismatches, and structural anomalies. Each table was standardized and validated prior to modeling:

### 1. Sales Fact Table (`Fact_Sales`)
| Before Cleaning | After Cleaning |
| :---: | :---: |
| ![Sales Before](sales-before.png) | ![Sales After](sales-after.png) |

### 2. Products Dimension (`Dim_Products`)
| Before Cleaning | After Cleaning |
| :---: | :---: |
| ![Products Before](products-before.png) | ![Products After](products-after.png) |

### 3. Customers Dimension (`Dim_Customers`)
| Before Cleaning | After Cleaning |
| :---: | :---: |
| ![Customers Before](customers-before.png) | ![Customers After](customers-after.png) |

---

## ⭐ Phase 2: Star Schema Data Modeling
Designed a clean **Star Schema** with one-to-many (`1:*`) single-direction relationships flowing from dimension tables (`Dim_Products`, `Dim_Customers`, `Dim_Date`) into the central `Fact_Sales` table, ensuring fast DAX query execution and unambiguous filter propagation.

![Star Schema Data Model](star-schema.png)

---

## 💡 Key Business & Data Quality Insights
1. **Steady Multi-Year Performance & Seasonality:** Annual revenue remained stable across 2020–2023 (`19.97M` to `20.48M`), with peak monthly revenue occurring in **August (`7.2M`)** and **March (`7.1M`)**.
2. **Category Drivers:** **Women's Fashion (`10.4M`)**, **Girls' Fashion (`9.9M`)**, and **Boys' Fashion (`9.5M`)** lead overall revenue, while **Men's Fashion (`7.9M` revenue vs. `2.6M` profit)** shows noticeable margin compression compared to **Beauty & Personal Care (`5.5M` profit on `8.5M` revenue)**.
3. **SKU Margin Risk:** **38 out of 100 active products** operate at low profit margins, with items like *Grooming Kit (`1.2K` profit)* and *Carry On Luggage (`10.7K` profit)* requiring pricing or supplier cost review.
4. **Data Quality Recommendation (CRM & POS):** Approximately half of recorded transactions lack customer demographic attributes or assigned sales representative IDs. Enforcing mandatory customer/rep capture at checkout is recommended to unlock complete demographic and team attribution.

---

## 👤 Author
**Yahia Farag** — Data Analyst & Business Intelligence Specialist  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/yahiafarag)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-black?style=flat&logo=vercel)](https://yahia-farag.vercel.app)
