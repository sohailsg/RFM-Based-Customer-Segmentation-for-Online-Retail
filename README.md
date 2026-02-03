# Online Retail Customer Segmentation (RFM + K-Means)

Unsupervised learning project that clusters customers from the **Online Retail II** transaction dataset into **actionable marketing segments** using **RFM (Recency, Frequency, Monetary)** features + **K-Means**.

---

## 1) Problem Statement

E-commerce businesses typically have thousands of customers but limited bandwidth and budget for personalized marketing.

So the practical question becomes:

- **Who should we reward and protect (high-value loyalists)?**
- **Who is slipping away and needs a win-back campaign?**
- **Who is new/low-value but worth nurturing?**

This project turns raw invoice-level transactions into customer-level RFM features and uses clustering to discover **natural groupings** in purchasing behavior.

---

## 2) Dataset

**Source:** UCI Machine Learning Repository  
**Dataset:** *Online Retail II* (ID: 502)  
**Link (official):** https://archive.ics.uci.edu/dataset/502/online+retail+ii  
**File:** `online_retail_II.xlsx` (≈43.5 MB)  
**Time period:** 01/12/2009 – 09/12/2011 (UK-based online retailer)

### Columns (as described by UCI)

- `InvoiceNo` / `Invoice` (transaction id; cancellations often start with **"C"**)
- `StockCode`
- `Description`
- `Quantity`
- `InvoiceDate`
- `UnitPrice` / `Price`
- `CustomerID` / `Customer ID`
- `Country`

> Note: Column names may differ slightly depending on the sheet/version. The notebook expects fields like `Invoice`, `InvoiceDate`, `Customer ID`, etc.

---

## 3) Approach

### A) Data exploration & cleaning
Typical cleaning steps (implemented in the notebook) include:

- Keeping valid invoices / filtering cancellations (based on invoice format)
- Handling missing `Customer ID`
- Removing negative quantities (returns) depending on the analysis choice
- Creating a sales metric per line item:
  - `SalesLineTotal = Quantity * UnitPrice`

### B) Feature engineering: RFM
We aggregate transactions **per customer**:

- **MonetaryValue**: total spend (sum of `SalesLineTotal`)
- **Frequency**: number of unique invoices
- **Recency**: days since last purchase (relative to the most recent invoice date in the dataset)

### C) Scaling
RFM values are on very different scales, so we standardize features via **StandardScaler**.

### D) Clustering
- Train K-Means across a range of `k` values (2–12)  
- Compare **inertia** (elbow method) and **silhouette score**  
- Fit final K-Means model (the notebook uses `k=4`)

### E) Outlier handling
High spenders and extremely frequent buyers can dominate cluster boundaries. The notebook separates outliers (IQR-based) and assigns **special segments** like:

- **PAMPER** (monetary outliers)
- **UPSELL** (frequency outliers)
- **DELIGHT** (extreme high monetary + high frequency)

---

## 4) Outputs

### Customer segments (example mapping used in the notebook)

- **RETAIN**: solid customers worth keeping warm
- **RE-ENGAGE**: customers who haven’t purchased recently
- **NURTURE**: low-value or newer customers with growth potential
- **REWARD**: high-value loyal customers

Outlier segments:

- **PAMPER**: very high spenders (high monetary)
- **UPSELL**: very frequent buyers with lower basket value
- **DELIGHT**: extreme top-tier customers

### Visualizations included
- RFM distributions (histograms, box plots)
- Inertia + silhouette vs. `k`
- 3D cluster scatter (Monetary, Frequency, Recency)
- Cluster size and mean RFM values

---

## 5) How to Run

### Step 1: Create the expected folder structure
```bash
mkdir -p data
```

### Step 2: Download the dataset
Download **online_retail_II.xlsx** from the official UCI dataset page:
- https://archive.ics.uci.edu/dataset/502/online+retail+ii

Place it here:
```
./data/online_retail_II.xlsx
```

> The repo’s `.gitignore` ignores `*.xlsx`, so the dataset won’t be committed.

### Step 3: Install dependencies
Option A (as-is, full environment):
```bash
pip install -r requirements.txt
```

Option B (minimal, if you want a clean env):
```bash
pip install pandas numpy scikit-learn matplotlib seaborn openpyxl jupyter
```

### Step 4: Run the notebook
```bash
jupyter notebook online-retail-data-clustering.ipynb
```

---

## 6) Repository Structure

- `online-retail-data-clustering.ipynb` – full analysis pipeline
- `requirements.txt` – Python dependencies
- `.gitignore` – ignores `.venv/` and `*.xlsx` (dataset)
- `README.md` – this file

---

## 7) Reference / Citation

Chen, D. (2012). *Online Retail II* [Dataset]. UCI Machine Learning Repository.  
DOI: https://doi.org/10.24432/C5CG6D

---

## 8) Future Improvements (optional ideas)

- Compare with **GMM**, **DBSCAN**, or **Hierarchical clustering**
- Use **log transforms** for heavy-tailed Monetary values
- Add **time-based features** (seasonality, inter-purchase gaps)
- Validate segments with downstream metrics (retention, CLV uplift)
