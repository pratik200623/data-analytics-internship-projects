# 📊 Sales Data Analysis Dashboard — 2-Week Internship Mini Project

End-to-end **Data Analytics** project analyzing 5,000+ Indian e-commerce transactions across 2025, following the complete analytics lifecycle:

> **Data → Cleaning → Analysis → Visualization → Dashboard (Power BI) → Business Insights**

---

## 📁 Project Contents

| File | Description |
|---|---|
| `indian_ecommerce_sales_5k_raw.csv` | Raw e-commerce sales dataset (`5,075` rows × `13` columns) |
| `indian_ecommerce_sales_5k_cleaned.csv` | Cleaned & feature-engineered dataset (`4,954` rows × `16` columns) ready for Power BI |
| `sales_analysis.ipynb` | Executed Jupyter Notebook (`21` code cells, `5` embedded charts, `0` errors) |
| `Sales_Data_Analysis_Project_Report.pdf` | 6-page project report (Executive Summary, Cleaning Pipeline, 5 Visual Charts & 6 Business Insights) |
| `Sales_Data_Analysis_Presentation.pptx` | 9-slide presentation deck summarizing KPIs, visual findings, Power BI design & recommendations |

---

## 🛠️ Tech Stack
- **Python 3.11** — `pandas`, `numpy`, `matplotlib`
- **Jupyter Notebook** — Interactive data profiling, cleaning, EDA, and visualization
- **Power BI Desktop** — Star-schema data modeling, DAX measures, interactive KPI cards, charts & slicers

---

## 1. 📥 Data Overview (`indian_ecommerce_sales_5k_raw.csv`)
- **Raw Volume:** `5,075` rows × `13` columns (`order_id`, `order_date`, `customer_id`, `customer_name`, `city`, `state`, `category`, `product_name`, `quantity`, `unit_price_inr`, `discount_pct`, `payment_method`, `order_status`)
- **Data Quality Issues Found During Profiling:**
  - `75` exact duplicate rows
  - `46` rows with invalid non-positive quantities (`quantity <= 0`, e.g. `-1`)
  - `136` missing values in `unit_price_inr` and `195` missing values in `discount_pct`
  - Inconsistent text & typos in `city` (`"Banglore"`, `"mumbai"`) and `payment_method` (`"upi"`, `"COD"`)
  - Mixed `order_date` string formats (`4,789` `YYYY-MM-DD`, `79` `DD/MM/YYYY`, `86` `DD-Mon-YYYY`)

---

## 2. 🧹 Data Cleaning & Feature Engineering

| Cleaning Step | Action Taken | Result |
|---|---|---|
| **Deduplication** | `df.drop_duplicates().copy()` | `5,075 → 5,000` rows (`75` duplicates removed) |
| **Invalid Quantities** | `df = df[df["quantity"] > 0].copy()` | `5,000 → 4,954` rows (`46` invalid rows removed) |
| **Missing Discounts** | `fillna(0)` on `discount_pct` | `0` nulls (missing discount = 0% discount) |
| **Missing Unit Prices** | Group-wise median imputation via `groupby("product_name")["unit_price_inr"].transform("median")` | `0` nulls (each product imputed with its own median price) |
| **Text Standardization** | `.str.strip()`, `.str.title()`, `.replace(...)` | `10` clean cities, `5` clean payment methods |
| **Date Parsing Fix** | ISO-first `YYYY-MM-DD` parsing + `dayfirst=True` fallback for non-ISO rows | Fixed silent month/day swap on `1,674` ISO rows in `pandas 3.1.2` |
| **Feature Engineering** | Added `net_sales_inr`, `order_month`, `order_month_name` | Final schema: **`4,954` rows × `16` columns** |

**Net Sales Formula:**
```python
df["net_sales_inr"] = (
    df["quantity"] * df["unit_price_inr"] * (1 - df["discount_pct"] / 100)
).round(2)
```

---

## 3. 📈 Exploratory Data Analysis & Core KPIs

To prevent overstating realized revenue, **core financial KPIs** are calculated strictly on `Delivered` orders, while `Returned`, `Cancelled`, and `Pending` orders are tracked separately.

### Core Delivered KPIs (`order_status == "Delivered"`)
| Metric | Value |
|---|---|
| **Total Delivered Sales** | **₹9,250,121.50** |
| **Total Delivered Orders** | **3,903** (`78.78%` of cleaned orders) |
| **Total Units Sold** | **7,001** |
| **Active Buyers** | **1,156** (`86.85%` repeat buyers) |
| **Average Order Value (AOV)** | **₹2,370.00** |
| **Peak Sales Month** | **October** (`₹1,085,833.85`, `469` orders) |
| **Lowest Sales Month** | **December** (`₹576,897.55`, `283` orders) |
| **Monthly Linear Trend** | **`+₹17,314.28 / month`** (Q1 `₹2.07M` → Q4 `₹2.60M`) |
| **Top Product (Revenue)** | **Smartwatch** (`₹1,354,461.30`, `188` orders) |
| **Top Product (Order Volume)** | **Wireless Earbuds** (`198` orders) |
| **Top City / State** | **Mumbai** (`₹1,713,460.65`, `18.52%`) / **Maharashtra** (`₹3,267,275.05`, `35.32%`) |
| **Top Category** | **Electronics** (`₹4,472,553.35`, `48.35%`) |
| **Top Payment Method** | **UPI** (`1,782` orders, `45.66%` share, `₹4,113,975.90`) |

### Order Status Pipeline Breakdown (All `4,954` Cleaned Orders)
| Order Status | Orders | Share | Net Value (INR) |
|---|---:|---:|---:|
| **Delivered** | 3,903 | 78.78% | ₹9,250,121.50 |
| **Returned** | 423 | 8.54% | ₹962,352.70 |
| **Cancelled** | 381 | 7.69% | ₹913,210.50 |
| **Pending** | 247 | 4.99% | ₹572,556.60 |
| **Total** | **4,954** | **100.00%** | **₹11,698,241.30** |

---

## 4. 📊 Visualizations (in `sales_analysis.ipynb`)
The notebook generates **5 publication-ready Matplotlib charts (`150 dpi`)**:
1. **Monthly Delivered Sales & Linear Trend** — Column + trendline highlighting the October festive peak and December dip.
2. **Top 10 Best-Selling Products** — Horizontal bar comparison by revenue vs order count.
3. **Regional Performance (State & City)** — State-level and city-level revenue distribution.
4. **Category Revenue & Order-Status Risk** — Revenue contribution alongside category-wise return/cancellation rates.
5. **Payment Method Mix & Discount-Tier Impact** — Checkout share, AOV by payment mode, and discount band performance.

---

## 5. 🖥️ Power BI Dashboard Blueprint
Summary of the Power BI semantic model and visual architecture built on the cleaned dataset:

- **Data Loading:** Import `indian_ecommerce_sales_5k_cleaned.csv` as table `Sales` (verify data types: `order_date` = Date, `net_sales_inr` = Fixed Decimal, `quantity` = Whole Number).
- **Data Modeling:**
  - Create a calculated calendar table `'Date'` (`CALENDAR(MIN(Sales[order_date]), MAX(Sales[order_date]))`), mark it as Date Table, and sort `Month Name` by `Month Number`.
  - Build a `1:*` single-direction relationship: `'Date'[Date] -> Sales[order_date]`.
  - Assign Geographic Data Categories to `Sales[city]` (City) and `Sales[state]` (State or Province).
- **Core DAX Measures:**
  ```dax
  Total Sales =
  CALCULATE(SUM(Sales[net_sales_inr]), Sales[order_status] = "Delivered")

  Total Orders =
  CALCULATE(DISTINCTCOUNT(Sales[order_id]), Sales[order_status] = "Delivered")

  Average Order Value (AOV) =
  DIVIDE([Total Sales], [Total Orders], 0)

  MoM Sales Growth % =
  VAR PrevMonthSales = CALCULATE([Total Sales], DATEADD('Date'[Date], -1, MONTH))
  RETURN DIVIDE([Total Sales] - PrevMonthSales, PrevMonthSales, 0)

  Return Rate % =
  VAR ReturnedOrders = CALCULATE(DISTINCTCOUNT(Sales[order_id]), REMOVEFILTERS(Sales[order_status]), Sales[order_status] = "Returned")
  VAR AllOrders = CALCULATE(DISTINCTCOUNT(Sales[order_id]), REMOVEFILTERS(Sales[order_status]))
  RETURN DIVIDE(ReturnedOrders, AllOrders, 0)
  ```
- **Dashboard Visuals & Slicers:**
  - **Top KPI Cards:** `Total Sales`, `Total Orders`, `AOV`, `Units Sold`, `Return Rate %`
  - **Charts:** Line & Clustered Column Chart (Monthly Sales & Trend), Clustered Bar Chart with Top-10 Filter (Top Products), Filled Map / Clustered Bar (Regional Sales), Donut Chart (Category & Payment Share)
  - **Interactive Slicers:** `Month`, `Category`, `State / City`, `Payment Method`

---

## 6. 💡 Key Business Insights & Recommendations

1. **Festive H2 Surge & Post-Diwali Drop:** Revenue grew steadily from Q1 (`₹2,070,608.00`) to Q4 (`₹2,599,655.00`) at `+₹17,314.28/month`, peaking in **October (`₹1,085,833.85`, +24.18% MoM)** before dropping **-38.43%** in December (`₹576,897.55`).
   - *Action:* Front-load inventory and festive ads in Sep–Nov, and run targeted year-end retention bundles in December.
2. **Electronics Drives Nearly Half of Revenue:** `Electronics` generated **`₹4,472,553.35` (`48.35%`)**, led by `Smartwatch` (`₹1,354,461.30`), while `Wireless Earbuds` led order volume (`198` orders).
   - *Action:* Cross-sell high-velocity accessories (`Wireless Earbuds`, `Gaming Mouse`) with high-ticket `Smartwatch` bundles.
3. **Fashion Return Rate Is 3–4× Higher Than Other Categories:** `Fashion` has an **`18.62%` return rate** vs `Electronics` (`6.04%`), `Beauty` (`5.65%`), `Home & Kitchen` (`4.67%`), and `Sports` (`4.52%`), contributing heavily to `₹962,352.70` in returned orders.
   - *Action:* Add interactive size/fit guides, stricter QC, and return-reason tracking on Fashion SKUs.
4. **Heavy Concentration in Maharashtra & Top 3 Metros:** `Maharashtra` contributes **`35.32%` (`₹3,267,275.05`)**, and Mumbai + Bengaluru + Delhi generate **`48.96%`** of total sales, while Tier-2 cities like Jaipur (`3.85%`) and Nagpur (`3.70%`) remain under-penetrated.
   - *Action:* Optimize fulfillment hubs in the top 3 metros and run localized Tier-2 acquisition campaigns.
5. **UPI Leads Volume, Cards Lead AOV:** `UPI` accounts for **`45.66%`** of Delivered orders (`₹4,113,975.90`), while `Credit Card` delivers a higher AOV (`₹2,577.26`).
   - *Action:* Keep UPI checkout one-tap frictionless and offer Credit/Debit Card EMI perks on high-ticket Electronics.
6. **Strong Repeat-Buyer Base & Low-Discount Reliance:** **`86.85%`** of active buyers are repeat customers generating **`96.33%` (`₹8,910,419.70`)** of Delivered revenue, and **`64.04%`** of sales occur at `0%–5%` discount.
   - *Action:* Reallocate deep-discount (`15%–20%`) promo spend into a VIP repeat-customer loyalty program.

---

## ▶️ How to Run Locally
```bash
# 1. Clone the repository
git clone https://github.com/pratik200623/data-analytics-internship-projects.git
cd data-analytics-internship-projects/01-sales-data-analysis-dashboard

# 2. Create a virtual environment & install dependencies
python -m venv .venv
.venv\Scripts\activate
pip install pandas numpy matplotlib jupyter

# 3. Launch Jupyter Notebook
jupyter notebook sales_analysis.ipynb
```
