# 📊 Superstore Sales & Profitability Analysis (2014–2017)

An end-to-end ETL, SQL/Python exploratory data analysis (EDA), Databricks serving, and Power BI dashboarding project on the **Superstore** retail dataset (`9,994` order lines across `22` features from **2014 to 2017**). This project uncovers why top-line revenue growth repeatedly failed to translate into bottom-line profit across specific years, months, categories, sub-categories, regions, segments, and states.

---

## 🏗️ End-to-End ETL & Analytics Architecture

![End-to-End ETL & Analytics Architecture](images/etl_architecture.jpg)

1. **Extract:** Ingest raw Superstore retail orders data (`Dataset.csv`, 2014–2017).
2. **Transform:** Clean, standardize, parse dates (`Order Date`), and engineer features (`Year`, `Month`) using **Python & Pandas** (`1_Data_Cleaning_overall.ipynb`), producing `Cleaned_dataset.csv` (`9,994 rows × 22 columns`).
3. **Analyze:** Perform Exploratory Data Analysis (EDA), sales & profit analysis, and year-wise root-cause analysis using **SQLite / SQL (`ipython-sql`)** (`2_Data_Analysis_year_wise.ipynb`).
4. **Load & Serve:** Load the cleaned dataset into **Databricks Tables (Storage)** and query it via a **Databricks SQL Warehouse (Compute)** for fast analytics.
5. **Connect:** Connect **Power BI** to the Databricks SQL Warehouse via SQL connection.
6. **Visualize:** Build an interactive **Power BI Dashboard** (`Superstore_Sales_Dashboard.pbix`) covering sales, profit, margin, regional, and category insights.

---

## 📁 Project Structure

```text
Superstore_Sales_Profitability_Analysis/
├── 1_Data_Cleaning_overall.ipynb      # Data cleaning, feature engineering & overall EDA
├── 2_Data_Analysis_year_wise.ipynb    # Year-wise deep dive & root-cause business problem analysis
├── Dataset.csv                        # Raw Superstore dataset
├── Cleaned_dataset.csv                # Cleaned dataset (9,994 rows × 22 columns)
├── Superstore_Sales_Dashboard.pbix    # Interactive Power BI dashboard
├── images/                            # Architecture, dashboard & analysis summary visuals
│   ├── etl_architecture.jpg
│   ├── powerbi_dashboard.jpg
│   └── analysis_summary.jpg
├── requirements.txt                   # Python dependencies
└── README.md                          # Project documentation & key findings
```

---

## 🛠️ Tech Stack & Setup

* **Language & Libraries:** Python 3, `pandas`, `numpy`, `matplotlib`, `seaborn`, `ipython-sql` (`%%sql` / SQLite)
* **Data Platform & BI:** Databricks (Tables & SQL Warehouse), Power BI (`Superstore_Sales_Dashboard.pbix`)

```bash
pip install -r requirements.txt
```

---

## 📈 Interactive Power BI Dashboard (`Superstore_Sales_Dashboard.pbix`)

![Superstore Sales Dashboard](images/powerbi_dashboard.jpg)

* **KPI Cards:** Total Sales (**$2.30M**) and Total Profit (**$286.40K**).
* **Interactive Slicers:** Filter dynamically by **Year** (`2014`–`2017`) and **Month**.
* **Visual Breakdowns:**
  * **Sum of Profit by Sub-Category:** Led by Copiers (`56K`), Phones (`45K`), and Paper (`34K`).
  * **Sum of Sales by Region:** West (`$725.46K`, `31.58%`), East (`$678.78K`, `29.55%`), Central (`$501.24K`, `21.82%`), and South (`$391.72K`, `17.05%`).
  * **Sum of Sales & Profit by Year:** Steady revenue growth from `$0.48M` (2014) to `$0.73M` (2017) alongside profit growing from `$0.05M` to `$0.09M`.
  * **Sum of Sales & Profit by Segment:** Consumer (`$1.16M` sales / `$0.13M` profit), Corporate (`$0.71M` / `$0.09M`), and Home Office (`$0.43M` / `$0.06M`).
  * **Sum of Sales & Profit by Ship Mode:** Standard Class (`$1.36M` / `$0.16M`), Second Class (`$0.46M` / `$0.06M`), First Class (`$0.35M` / `$0.05M`), and Same Day (`$0.13M`).

---

## 🗺️ Overall & Year-Wise Analysis Summary

![Overall and Year-Wise Analysis Summary](images/analysis_summary.jpg)

* **Overall Portfolio Totals (2014–2017):** **$2.30M** (`22.9 lakh`) Sales | **$286.4K** (`2.8 lakh`) Profit | **12.46%** Overall Profit Margin (**12.42%** Avg Margin) | **37,873** Total Quantity | **9,994** Entries.
* **Consistently High-Margin Sub-Categories (All 4 Years):** **Labels**, **Papers**, **Envelopes**, **Copiers**, and **Fasteners**.
* **10 States with Overall Negative Profit:** Texas (`-$25,729`), Ohio (`-$16,971`), Pennsylvania (`-$15,560`), Illinois (`-$12,608`), North Carolina (`-$7,491`), Colorado (`-$6,528`), Tennessee (`-$5,342`), Arizona (`-$3,428`), Florida (`-$3,399`), and Oregon (`-$1,190`).

| Year | Total Sales | Total Profit | Profit Margin | Avg Discount | Units Sold | Orders (Rows) | Negative-Profit Sub-Categories |
|---|---|---|---|---|---|---|---|
| **2014** | ~$480K | ~$49K | 10.23% | 15% | 7,581 | 1,993 | Bookcases, Tables |
| **2015** | ~$470K | ~$61K | 13.00% | 15% | 7,979 | 2,102 | Bookcases, Tables, Supplies |
| **2016** | ~$600K | ~$81K | 13.42% | 15% | 9,837 | 2,587 | Tables, Supplies |
| **2017** | ~$730K | ~$93K | 12.93% | 15% | 12,476 | 3,312 | Bookcases, Tables, Machines, Supplies |

---

## 🧹 Phase 1: Data Cleaning & Overall EDA (`1_Data_Cleaning_overall.ipynb`)

* **Data Cleaning & Feature Engineering:** Handled data types, parsed order/ship dates, extracted `Year` and `Month`, and exported `Cleaned_dataset.csv` (`9,994` rows, `22` columns).
* **Overall Performance:** Analyzed overall sales, profit, and profit margins across **Regions**, **States & Cities**, **Ship Modes**, and **Customer Segments**.

---

## 🔍 Phase 2: Year-Wise Root-Cause Analysis (`2_Data_Analysis_year_wise.ipynb`)

### 1. Overall Profit Margin Drop in 2017 (13.43% → 12.74%)
* Despite strong revenue growth in 2017, overall profit margin compressed due to heavy discounting in the **Central** and **South** regions, **Binders** margin collapse, and **Machines** flipping negative.

### 2. Furniture Margin Drops (2015 & 2017)
* **Tables** and **Bookcases** dragged down the Furniture category in both 2015 and 2017 due to aggressive discounting.

### 3. Office Supplies & Binders 2017 Anomaly
* **Binders** revenue grew **+46.5%** ($49.7K → $72.8K), but profit fell **-24.9%** ($10.2K → $7.7K) and margin was cut in half (**20.56% → 10.54%**).
* **Root Cause:** 60%–80% discount orders surged from 154 to 205 (**-116.2% margin**, **-$15,800.57 loss**), led by **Texas (-$5,453)** and **Illinois (-$5,155)** at 80% fixed discounts, and a **Home Office** segment collapse (+$3,120 → -$249).

### 4. Technology Margin Shift in 2016 (20.58% → 17.57%) & Machines 2017 Loss (-$2,869)
* Technology margin dipped in 2016 before **Machines** flipped into a **-$2,869** loss in 2017 despite strong margins in prior years.

### 5. Sub-Category Defect Analysis: Tables, Bookcases & Supplies
* **Tables (-$17,725 total):** Negative profit in **every year (2014–2017)**. Even 1%–20% discounts turn Tables unprofitable (-0.67% margin), while 40%+ discounts (122 orders) caused **-$27,295.90** in losses (-42.14% margin). East region alone lost **-$11,025.38** (37.4% avg discount).
* **Bookcases (Profitable only in 2016: +$212.47):** 2016 had the lowest average discount (19.0%). In 2014, 2015, and 2017, 40%+ discount orders (-83.44% margin, -$8,150.75) pulled Bookcases into the red.
* **Supplies (Profitable only in 2014: +$490.06):** Razor-thin base margin (5.44% at 0% discount) means any 1%–20% discount flips Supplies to **-19.24% margin (-$2,907.49)**.

### 6. Monthly + Yearly Sales vs. Profit Anomalies
* **October Dip Every Year:** Order volume drops sharply every October after the September Q3-end surge (2014: 268 → 159 orders; 2015: 293 → 166; 2016: 363 → 196; 2017: 459 → 298).
* **March 2014 ($55.7K Sales, $499 Profit, 0.90% Margin):** Heavy losses in **Tables (-$1,380)** and **Machines (-$1,255)** wiped out profit.
* **March & November 2016:** March (6.98% margin) had the highest avg discount (**19.1%**); November (5.05% margin) was dragged down by **Machines (-$5,221)**.
* **November 2017 & Aug–Dec 2017:** Sales surged from **$63.1K (Aug)** to **$118.4K (Nov)**, but profit stayed flat ($9.0K → $9.7K, margin falling from **14.32% to 8.18%**) due to **Machines (-$4,496)**, **Tables (-$1,176)**, and **Binders (-$973)**.

### 7. Region-Wise Sales vs. Profit (Central & South)
* **Central (7.92% margin on $501.2K sales):** Highest average discount (**24.0%**, more than double West's 10.9%), driven by 70%–80% discounts in Texas and Illinois.
* **South (Most Volatile Region):** Margin swung from **11.44% (2014)** → **11.66% (2015)** → **18.91% (2016)** → **7.20% (2017)** due to its smaller revenue base ($391.7K) magnifying large high-discount orders.

### 8. Segment-Wise Sales vs. Profit (Consumer & Corporate)
* **Consumer (11.55% margin on $1.16M sales):** Generates **50.6%** of total revenue but has the lowest margin due to a **15.8% average discount** and high volume in discounted Furniture/Binders.
* **Corporate (15.0% in 2016 → 11.1% in 2017):** **Technology** profit in Corporate collapsed from **25.24% ($19,088)** in 2016 to **11.05% ($9,787)** in 2017, while Furniture fell from 4.10% to 1.79%.

### 9. State-Wise Profit Analysis (Top 4 Loss-Making States)
All 4 states posted **negative profit in every single year (2014–2017)** due to **32.5%–39.0% average discounts**:

| State | Total Sales | Total Profit | Profit Margin | Avg Discount | Primary Loss Drivers |
|---|---|---|---|---|---|
| **Texas** | $170,188.05 | **-$25,729.36** | -15.12% | 37.0% | Binders (-$14,705), Appliances (-$6,147) |
| **Ohio** | $78,258.14 | **-$16,971.38** | -21.69% | 32.5% | Machines (-$11,771), Phones (-$2,779), Tables (-$2,715) |
| **Pennsylvania** | $116,511.91 | **-$15,559.96** | -13.35% | 32.9% | Binders (-$4,571), Phones (-$3,607), Bookcases (-$2,897) |
| **Illinois** | $80,166.10 | **-$12,607.89** | -15.73% | 39.0% | Binders (-$7,204), Tables (-$4,310) |

---

## 💡 Key Recommendations

1. **Cap Discounts on Low-Margin Sub-Categories:** Restrict discounts on **Tables**, **Bookcases**, and **Supplies** (even 1%–20% discounts turn Tables and Supplies negative).
2. **Eliminate 60%–80% Fixed Discounts in Toxic States:** Audit and restructure discount policies in **Texas**, **Illinois**, **Ohio**, and **Pennsylvania**, especially on **Binders** and **Machines**.
3. **Protect Q4 Holiday Margins:** Prevent high-ticket **Machines** and **Tables** discounting during November/December surges so revenue growth translates into net profit.
