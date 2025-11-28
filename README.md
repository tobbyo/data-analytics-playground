# 📊 Grants Overview — Power BI Project

A lightweight Power BI report built using open Canada government grant data, focused on API ingestion, data engineering, modeling, and interactive reporting.

---

## ⚙️ Power Query / Data Engineering

### Key steps implemented in Power Query

#### **JSON expansion**
- Drill into `result.records` from the CKAN API
- Expand the records list into a flat tabular structure

#### **Paging function**

**Function query:** `GetGrantsPage(offset as number) as table`

**Parameters:**
- `resource_id = "1d15a62f-5656-49ad-8c88-f40ce689d831"`
- `limit = "5000"`
- `offset = Number.ToText(offset)`

**Handles:**
- JSON → table
- Column selection
- Type conversions:
  - `agreement_value` → number
  - `agreement_start_date`, `agreement_end_date` → date
  - text cleanup for program, province, etc.

#### **Paging orchestrator**

**Main query:** `Grants_AllPages`

- Generates a list of offsets (e.g., `0, 5000, 10000, …`)
- Calls `GetGrantsPage` for each offset
- Combines all results using `Table.Combine`

#### **Basic cleaning**
- Removed technical fields (`help`, `success`, links, internal metadata)
- Replaced missing provinces with `"Unknown"`
- Trimmed and normalized program names

---

## 🧠 Data Model & DAX

**Main table:** `Grants_AllPages`

### Key calculated columns

- #### Province Clean
    ```DAX
    Province Clean =
    VAR p = TRIM(Grants_AllPages[recipient_province])
    RETURN IF(p = "" || ISBLANK(p), "Unknown", p)
    ```
- #### Agreement Year
    ```DAX
    Agreement Year = YEAR(Grants_AllPages[agreement_start_date])
    ```
Key measures exapmle:
- #### Total Agreement Value
    ```DAX
    Total Agreement Value = SUM(Grants_AllPages[agreement_value])
    ```
- #### Total Agreement Value
    ```DAX
    Agreement Count = COUNTROWS(Grants_AllPages)
    ```
---
## 🧭 Report Pages & Interactions

### 1. Overview Page

High-level view of grant funding across Canada:

- **KPI Card**
  - Total Agreement Value (filtered by year/province)

- **Bar Chart – Total Value by Province**
  - Axis: `Province Clean`
  - Values: `Total Agreement Value`

- **Bar Chart – Total Value by Program**
  - Axis: `Program Clean`
  - Values: `Total Agreement Value`
  - (Often filtered to Top N programs for readability)

- **Table – Top Recipients**
  - Columns: recipient name, total agreement value
  - Sorted descending by total value

- **Slicers**
  - `Agreement Year` (numeric, often using a “Between” slider)
  - Optional additional slicers (e.g., agreement type)

This page is designed as the **entry point** for exploring where funding is going across provinces and programs.

---
### 2. Province Details (Drill-through Page)

Drill-through target data from the province bar chart.

**Drill-through field:**
- `Province Clean` added to the Drill-through well

**Visuals:**
- Card: `Total Agreement Value` (selected province)
- Card: `Agreement Count`
- Table: recipients in the selected province
  - `recipient_legal_name`
  - `Total Agreement Value`
- Bar/Column chart: program breakdown
  - Axis: `Program Clean`
  - Values: `Total Agreement Value`

**Navigation:**
- Uses standard Power BI back button

**Usage Pattern:**
1. On Overview page, right-click a province bar  
2. Select **Drill through → Province Details**  
3. Explore programs & recipients  
4. Click **Back** to return

---

## 📁 Files

Typical folder contents:

- `GrantsOverview.pbix` — main Power BI report
- `GrantsOverview.pdf` — export for quick viewing
- `screenshot.png` — static preview
- `README.md` — this documentation

---
## 🚀 Possible Next Steps

Ideas for future enhancements:

- Dynamic paging using `result.total` (auto-detect page count)
- Filter to last *N* fiscal years in Power Query for performance
- YoY % change by province or program
- Recipient-level drill-through page
- Custom tooltips (e.g., per-program trends)
- Bookmark-based views:
  - “By Province”
  - “By Program”
  - “By Recipient”

---

## 🎯 Purpose

This project serves as:

### ✅ A portfolio piece showcasing:
- API integration and pagination in Power Query
- Data cleaning and modeling
- DAX measures and calculated columns
- Drill-through and interactive report design

### 🧪 A sandbox for experimenting with:
- Open government disclosure data
- Analytics and reporting patterns
