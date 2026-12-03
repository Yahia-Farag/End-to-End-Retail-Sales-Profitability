# Power Query Sales Data Cleaning & Star Schema Modeling

End-to-end data preparation and semantic data modeling project built in **Microsoft Power BI** and **Power Query (M)**. This case study demonstrates how three messy, unstandardized raw tables (`Fact_Sales`, `Dim_Customers`, and `Dim_Products`) were cleaned, validated to **100% column quality**, and structured into a single-direction **Star Schema** ready for DAX calculations and reporting.

> **Note on Table Previews:** All table screenshots below show a **sample preview of the first 15 rows** in Power Query Editor before/after transformation, while column quality profiles (`Valid`, `Error`, `Empty`) and summary metrics reflect the full dataset.

---

## Project Summary

| Table | Role | Key Raw Issues | Cleaning & Modeling Outcome |
| :--- | :--- | :--- | :--- |
| **`Fact_Sales`** | Fact Table | Unpromoted headers, sheet-name column (`FY-2020`), `ID-` prefixes, inconsistent text casing | Promoted headers, standardized categories, cleaned IDs, added `Revenue`, `Cost`, and `Profit` |
| **`Dim_Customers`** | Dimension | Inline `SalesRep Name` title rows, repeated headers, `89%` empty cells, reversed uppercase first names | Extracted & filled `SalesRep Name` and `Manager Name`, fixed & combined `Full Name` (`24` unique IDs) |
| **`Dim_Products`** | Dimension | Title banner (`Product Categories List!`), blank rows, unpromoted headers, category trapped in sheet name | Removed noise rows, promoted headers, mapped `Product Category` column (`100%` valid) |
| **`Dim_Date`** | Dimension | — | Built dedicated calendar table (`Date`, `Day Name`, `Month Name`, `Month Number`, `Month Short`) |

---

## 1. `Fact_Sales` — Data Cleaning (Before vs. After)

### Key Transformations Applied
* **Header Promotion & Filtering:** Removed the redundant sheet-name column (`FY-2020`) and promoted the true header row (`Invoice Date`, `Invoice ID`, `Product ID`, `Unit Price`, `Unit Cost`, `Quantity`, `Customer ID`, `City`, `Channel`, `Customer Type`, `Customer Satisfaction`).
* **Data Type Enforcement:** Assigned accurate data types (`Date`, `Decimal Number`, `Whole Number`, and `Text`).
* **ID & Text Standardization:** Stripped the `ID-` prefix from `Invoice ID` (`ID-5` → `5`), standardized `Channel` (`OnLine` → `Online`), and shortened `Customer Type` (`Loyal Customer` → `Loyal`).
* **Feature Engineering:** Added calculated columns for **`Revenue`**, **`Cost`**, and **`Profit`**.

### Before Cleaning *(Sample of first 15 rows)*
![Fact_Sales Before](sales-before.png)

### After Cleaning *(Sample of first 15 rows)*
![Fact_Sales After](sales-after.png)

---

## 2. `Dim_Customers` — Data Cleaning (Before vs. After)

### Key Transformations Applied
* **Structural Noise Removal:** Filtered out repeated inline column headers and extracted embedded `SalesRep Name:` group headers into a dedicated column.
* **Missing Value Imputation:** Applied **Fill Down** to populate `Manager Name` and `SalesRep Name` across all customer records, reducing empty cells in `Manager Name` from **89% to 0%**.
* **String Reversal & Casing Fix:** Reversed backwards uppercase first names (`MASSE` → `Essam`, `REEBA` → `Abeer`, `NASSAH` → `Hassan`) using `Text.Reverse` and `Text.Proper`.
* **Column Merging & Key Validation:** Merged `First Name` and `Last Name` into **`Full Name`** and verified `Customer ID` uniqueness (`24` distinct = `24` unique).

### Before Cleaning *(Sample of first 15 rows)*
![Dim_Customers Before](customers-before.png)

### After Cleaning *(Sample of first 15 rows)*
![Dim_Customers After](customers-after.png)

---

## 3. `Dim_Products` — Data Cleaning (Before vs. After)

### Key Transformations Applied
* **Category Extraction:** Retained the source sheet name (`Electronics`, `Automotive`, etc.) and renamed it to **`Product Category`**.
* **Noise & Blank Row Filtering:** Removed top title rows (`Product Categories List!`) and `null` spacer rows across combined category sheets.
* **Header Promotion:** Promoted row 7 (`Product ID`, `Product Name`, `Brand`, `Product URL`) to proper column headers with **100% Valid** quality across every column.

### Before Cleaning *(Sample of first 15 rows)*
![Dim_Products Before](products-before.png)

### After Cleaning *(Sample of first 15 rows)*
![Dim_Products After](products-after.png)

---

## 4. Data Model (`Star Schema`)

All cleaned tables were modeled in **Power BI Model View** following Star Schema best practices:
* **Relationships & Cardinality:** Connected `Dim_Customers` (`Customer ID`), `Dim_Products` (`Product ID`), and `Dim_Date` (`Date` → `Invoice Date`) to `Fact_Sales` using **One-to-Many (`1:*`)** relationships.
* **Filter Direction:** Configured strictly **Single-Direction** filtering from dimensions to the central fact table to prevent ambiguity and bi-directional filter traps.
* **Model Hygiene:** Hid redundant attributes (`City`, `Customer Type`) from report view and disabled implicit summarization (`Don't summarize`) on numeric fields.

![Star Schema Data Model](star-schema.png)

---

## Tools & Skills Demonstrated
* **Power Query (M Language):** Multi-sheet appending, conditional filtering, `Fill Down`, `Text.Reverse`, `Text.Proper`, type casting, and custom columns.
* **Data Modeling:** Star Schema architecture, `1:*` cardinality management, single-direction cross-filtering, and date table integration.
* **Microsoft Power BI Desktop**
