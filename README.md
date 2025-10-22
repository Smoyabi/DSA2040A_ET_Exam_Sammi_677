# DSA2040A_ET_Exam_Sammi_677

## 1. Project Overview
This repository contains the ET (Extract & Transform) deliverables for the DSA2040A mid-semester exam.  
Objective: extract, profile and clean a real transactional dataset, then apply meaningful transformations to produce analytics-ready CSV outputs. This project uses the UCI *Online Retail* dataset and demonstrates reproducible ETL using Jupyter notebooks.

**Student:** Sammi (ID suffix: 677)  
**Repository:** `ET_Exam_Sammi_677/`

---

## 2. Data Source
**Dataset:** Online Retail (UCI Machine Learning Repository) — transactional sales data for a UK-based online retailer.  
**Original file used:** `data/Online Retail.xlsx` (Excel). The extract notebook will convert and save it as `data/raw_data.csv`.

**Dataset description (brief):**
- Columns: `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`
- Rows: ~541,909 (satisfies ≥8,000 rows requirement)

**Source link:** UCI Machine Learning Repository — *Online Retail* (place a link to the UCI page in your repo if required).

---

## 3. ET Phases (what I did)

### Extract (`etl_extract.ipynb`)
- Read `data/Online Retail.xlsx` and saved as `data/raw_data.csv`.
- Performed profiling: `.head()`, `.info()`, `.describe()` (numeric + all).
- Identified and documented data quality issues:
  - Missing `CustomerID` values (quantified with counts & %).
  - Negative/zero `Quantity` (returns / error rows).
  - Cancellations (`InvoiceNo` starting with `C`) indicating returns.
  - Exact and logical duplicates.
- Created an incremental subset `data/incremental_data.csv` (most recent 30 days; fallback to last N rows if dates missing).
- Saved validated CSVs (overwrote `raw_data.csv` and wrote `incremental_data.csv`) and included assertions to ensure reproducibility.

### Transform (`etl_transform.ipynb`)
- Loaded validated CSVs and applied ≥5 transformations across categories:
  - **Cleaning:** removed cancellations, filtered non-positive quantities, dropped duplicates.
  - **Standardization:** normalized column names to `snake_case`, coerced dtypes, parsed dates.
  - **Enrichment:** derived `total_cost = quantity * unit_price`, `order_week`, `order_day`.
  - **Structural:** split `description` into `product_name` and `product_detail`.
  - **Categorization & Filtering:** created `sales_bracket` bins and removed extreme outliers (99.9th percentile).
- Produced `transformed/transformed_full.csv` and `transformed/transformed_incremental.csv`.
- Included before/after displays for each transformation and assertions (schema checks, row counts, duplicate checks).

**Bonus section (optional):**
- Customer-level aggregation (`customer_summary`) with `total_spent`, `avg_order_value`, `orders`, `items`.
- Pareto (80/20) visualization showing top products contributing to revenue.

---

## 4. Tools Used
- Python 3.x  
- Jupyter Notebook / JupyterLab  
- pandas (data cleaning & transformation)  
- numpy  
- openpyxl (read Excel)  
- matplotlib (visualizations)  

See `requirements.txt` for exact versions used.

---

## 5. Steps to Run the Project (reproducible from scratch)

1. **Clone the repo** (or download ZIP) and `cd` into the repo root:
   ```bash
   git clone <your-repo-url>
   cd ET_Exam_Sammi_677

2. Create & activate a virtual environment (recommended):

    python -m venv venv
    # Linux / macOS
    source venv/bin/activate
    # Windows (PowerShell)
    # .\venv\Scripts\Activate.ps1

3. **Install required packages:**

    pip install -r requirements.txt

4. Place the dataset:

    Put the downloaded Online Retail.xlsx into data/Online Retail.xlsx.

    (If already present, skip this step.)

5 **Run the extract notebook (converts Excel → CSV and performs profiling):**
# Option A: run interactively
jupyter lab
# then open and run etl_extract.ipynb from the notebook UI

# Option B: run headlessly (execute all cells)
jupyter nbconvert --to notebook --execute etl_extract.ipynb --ExecutePreprocessor.timeout=600 --output etl_extract_executed.ipynb

6. Run the transform notebook:
jupyter nbconvert --to notebook --execute etl_transform.ipynb --ExecutePreprocessor.timeout=600 --output etl_transform_executed.ipynb

7. Check outputs:

    data/raw_data.csv (validated raw CSV)

    data/incremental_data.csv (incremental subset)

    transformed/transformed_full.csv

    transformed/transformed_incremental.csv

8. Optional: view or export final reports / figures from notebooks or open outputs in Excel

## 6. Sample outputs / screenshots (examples)

Note: these are small sample excerpts — run the notebooks to regenerate exact outputs.
**Data quality summary (example table)**

| column     | issue                      | count  | severity | recommended_fix                       |
| ---------- | -------------------------- | ------ | -------- | ------------------------------------- |
| CustomerID | missing values             | 135080 | High     | Impute/flag or exclude from analytics |
| Quantity   | negative or zero values    | 10000  | High     | Treat as returns / filter             |
| InvoiceNo  | cancellations (starts 'C') | 5000   | Medium   | Exclude from sales KPIs               |

**Sample raw_data.csv head**
InvoiceNo,StockCode,Description,Quantity,InvoiceDate,UnitPrice,CustomerID,Country
536365,85123A,WHITE HANGING HEART T-LIGHT HOLDER,6,2010-12-01 08:26:00,2.55,17850,United Kingdom
...

**Sample transformed columns**
invoice_no,stock_code,description,quantity,invoice_date,unit_price,customer_id,country,total_cost,order_week,product_name,sales_bracket
...





