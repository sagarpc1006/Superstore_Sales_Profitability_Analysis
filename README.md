# Superstore Sales & Profitability Analysis

## 📌 Deep Dive: Why Did Binders Profit Drop in 2017?

### Executive Summary

In 2017, the **Binders** sub-category saw strong top-line revenue growth, but bottom-line profitability collapsed:

| Metric | 2016 | 2017 | Change | % Change |
|---|---|---|---|---|
| **Sales** | $49,683.32 | $72,788.04 | +$23,104.72 | **+46.5%** |
| **Profit** | $10,215.63 | $7,669.74 | -$2,545.89 | **-24.9%** |
| **Profit Margin** | **20.56%** | **10.54%** | -10.02 pp | **-48.7%** |
| **Quantity Sold** | 1,603 | 2,067 | +464 | +28.9% |
| **Order Lines** | 415 | 500 | +85 | +20.5% |

> **The Core Problem:** Selling 29% more binders generated 46.5% more revenue, but profit dropped by nearly 25%. Profit margin was cut in half.

---

## 🔍 The 5 Root Causes

```
                     ┌────────────────────────────────────────┐
                     │   2017 Binders Profit Drop (-$2,546)   │
                     └───────────────────┬────────────────────┘
                                         │
     ┌───────────────────┬───────────────┴───────────────┬───────────────────┐
     ▼                   ▼                               ▼                   ▼
1. Deep Discounts   2. Central Region             3. Toxic States      4. Home Office &
   (60%-80% surge)     Flipped to Loss               (TX & IL 80% off)    Shipping Margins
```

---

### Cause 1: Surge in Heavy-Discount (60%–80%) Orders
Binders sold at 0% to 39% discount were profitable and grew normally. However, **orders with 60%–80% discounts exploded**, carrying a disastrous **-116.2% profit margin**.

| Discount Tier | 2016 Orders | 2016 Profit | 2017 Orders | 2017 Profit | Margin (2017) |
|---|---|---|---|---|---|
| **0% (No Discount)** | 84 | +$9,011.76 | 107 | +$11,567.87 | +46.8% |
| **20% – 39%** | 177 | +$8,146.74 | 188 | +$11,902.44 | +34.6% |
| **60% – 80%** | **154** | **-$6,942.87** | **205** | **-$15,800.57** | **-116.2%** |

* Heavy-discount orders increased by **33%** (from 154 to 205).
* Losses from this tier alone grew by **-$8,857.70**, completely canceling out the +$6,311.81 gains made in the healthy tiers.

---

### Cause 2: Central Region Flipped from Profit to Severe Loss
While West and East remained healthy, the **Central region suffered a -$6,876.48 profit collapse**, turning deeply negative.

| Region | 2016 Profit | 2017 Profit | Profit Change | Avg Discount (2017) |
|---|---|---|---|---|
| **Central** | **+$2,919.34** | **-$3,957.14** | **-$6,876.48** | **48.0%** |
| **East** | +$2,802.65 | +$2,560.84 | -$241.81 | 40.0% |
| **South** | +$618.03 | +$405.97 | -$212.06 | 36.0% |
| **West** | +$3,875.63 | +$8,660.07 | +$4,784.44 | 28.0% |

---

### Cause 3: High Concentration of Losses in Specific States
Just two states (**Texas** and **Illinois**) accounted for **-$10,607.44** in losses due to fixed **80% discount** policies on Binders.

| State | 2016 Profit | 2017 Profit | Profit Change | Fixed Discount |
|---|---|---|---|---|
| **Texas** | -$2,207.24 | **-$5,452.58** | -$3,245.34 | 80% |
| **Illinois** | -$897.11 | **-$5,154.86** | -$4,257.75 | 80% |
| **North Carolina** | -$270.89 | **-$1,523.34** | -$1,252.45 | 70% |
| **Pennsylvania** | -$2,100.09 | **-$1,439.97** | +$660.12 | 70% |
| **Tennessee** | -$137.41 | **-$1,320.28** | -$1,182.87 | 70% |
| **Top 5 Losses Total** | **-$5,612.74** | **-$14,891.03** | **-$9,278.29** | **70% - 80%** |

* In 2017, single large orders at 80% discount caused catastrophic losses (e.g., Chicago order losing -$2,929; Houston order losing -$2,287).

---

### Cause 4: Collapse in the Home Office Segment
While Consumer and Corporate segments stayed profitable, the **Home Office** segment flipped into negative territory.

| Segment | 2016 Profit | 2017 Profit | 2016 Margin | 2017 Margin |
|---|---|---|---|---|
| **Consumer** | +$5,297.10 | +$4,990.19 | 20.6% | 13.3% |
| **Corporate** | +$1,798.80 | +$2,928.07 | 18.5% | 11.5% |
| **Home Office** | **+$3,119.74** | **-$248.51** | **21.9%** | **-2.5%** |

* Home Office experienced a **-$3,368.25 swing**, mainly driven by high-discount bulk orders placed in loss-making states.

---

### Cause 5: Shipping Mode Margin Compression
Shipping margins deteriorated across the two most heavily used modes:

| Ship Mode | 2016 Margin | 2017 Margin | 2016 Profit | 2017 Profit |
|---|---|---|---|---|
| **First Class** | +0.93% | **-9.64%** | +$107.39 | **-$921.70** |
| **Standard Class** | +26.36% | **+7.37%** | +$7,873.47 | **+$3,472.48** |
| **Second Class** | +27.82% | +32.49% | +$2,074.51 | +$3,917.53 |
| **Same Day** | +19.41% | +29.74% | +$160.27 | +$1,201.43 |

* **Standard Class** profit dropped by over **$4,400** as the volume of discounted goods shipped via standard delivery surged.
* **First Class** became completely unprofitable due to an average discount spike up to **48%**.

---

## 💻 Reproduction Code

### Python (Pandas)
```python
import pandas as pd

# Load cleaned dataset
df = pd.read_csv('Cleaned_dataset.csv')
binders = df[(df['Sub-Category'] == 'Binders') & (df['Year'].isin([2016, 2017]))].copy()

# 1. Discount Brackets Breakdown
binders['Bracket'] = pd.cut(binders['Discount'], bins=[-0.01, 0.0, 0.39, 0.80], 
                            labels=['0%', '1%-39%', '60%-80%'])
print(binders.groupby(['Year', 'Bracket'], observed=False)[['Sales', 'Profit']].sum())

# 2. Regional Shift
print(binders.pivot_table(index='Region', columns='Year', values='Profit', aggfunc='sum'))

# 3. Top Loss-Making States in 2017
state_p = binders.groupby(['State', 'Year'])['Profit'].sum().unstack('Year')
print(state_p[state_p[2017] < 0].sort_values(2017))
```

### SQL
```sql
-- 1. Profit by Discount Tier
SELECT 
    Year,
    CASE 
        WHEN Discount = 0 THEN '0% (No Discount)'
        WHEN Discount < 0.40 THEN '1%-39% (Low/Mid)'
        ELSE '60%-80% (Heavy)'
    END AS Discount_Bracket,
    COUNT(*) AS Orders,
    ROUND(SUM(Sales), 2) AS Total_Sales,
    ROUND(SUM(Profit), 2) AS Total_Profit,
    ROUND(SUM(Profit) / SUM(Sales) * 100, 2) AS Margin_Pct
FROM superstore
WHERE "Sub-Category" = 'Binders' AND Year IN (2016, 2017)
GROUP BY Year, Discount_Bracket
ORDER BY Year, Discount_Bracket;
```

---

## 🎯 Strategic Recommendations
1. **Cap Binders Discounting at 30%–40%:** Binders sold at 70%–80% discounts yield margins of -116%. Lowering or eliminating discounts above 40% will instantly stop bleed.
2. **Review Central Region & State-Level Pricing:** Investigate and revise automatic promotion rules in Texas (80% off) and Illinois (80% off).
3. **Restructure Freight & Express Shipping:** Re-evaluate First Class pricing so shipping subsidies are not applied on heavily discounted low-margin products.

---

## 📊 Completed Business Problem Analyses (`2_Data_Analysis_year_wise.ipynb`)

### 1. Sub-Category Defect Analysis (Tables, Bookcases & Supplies)
* **Tables (-$17,725 total):** Negative profit every year (2014–2017). Even 1%–20% discounts turn Tables unprofitable (-0.67% margin), while 40%+ discounts (122 orders) caused **-$27,295.90** in losses (-42.14% margin). East region alone lost **-$11,025.38** (37.4% avg discount).
* **Bookcases (Profitable only in 2016: +$212.47):** 2016 had the lowest average discount (19.0%). In 2014, 2015, and 2017, 40%+ discount orders (-83.44% margin, -$8,150.75) pulled Bookcases into the red.
* **Supplies (Profitable only in 2014: +$490.06):** Razor-thin base margin (5.44% at 0% discount) means any 1%–20% discount flips Supplies to **-19.24% margin (-$2,907.49)**.

### 2. Monthly + Yearly Sales vs. Profit Anomalies
* **October Dip Every Year:** Order volume drops sharply every October after the September Q3-end surge (e.g., 2014: 268 → 159 orders; 2017: 459 → 298).
* **March 2014 (0.90% margin):** Heavy losses in **Tables (-$1,380)** and **Machines (-$1,255)** wiped out profit.
* **March & November 2016:** March (6.98% margin) had the highest avg discount (19.1%); November (5.05% margin) was dragged down by **Machines (-$5,221)**.
* **November 2017 & Aug–Dec 2017:** Sales surged from $63.1K (Aug) to $118.4K (Nov), but profit stayed flat ($9.0K → $9.7K, margin falling from 14.32% to 8.18%) due to **Machines (-$4,496)**, **Tables (-$1,176)**, and **Binders (-$973)**.

### 3. Region-Wise Sales vs. Profit (Central & South)
* **Central (7.92% margin on $501.2K sales):** Highest average discount (**24.0%**, more than double West's 10.9%), driven by 70%–80% discounts in Texas and Illinois.
* **South (Most Volatile Region):** Margin swung from **11.44% (2014)** → **11.66% (2015)** → **18.91% (2016)** → **7.20% (2017)** due to its smaller revenue base ($391.7K) magnifying large high-discount orders.

### 4. Segment-Wise Sales vs. Profit (Consumer & Corporate)
* **Consumer (11.55% margin on $1.16M sales):** Generates 50.6% of total revenue but has the lowest margin due to a **15.8% average discount** and high volume in discounted Furniture/Binders.
* **Corporate (15.0% in 2016 → 11.1% in 2017):** **Technology** profit in Corporate collapsed from **25.24% ($19,088)** in 2016 to **11.05% ($9,787)** in 2017, while Furniture fell from 4.10% to 1.79%.

### 5. State-Wise Profit Analysis (Top 4 Loss-Making States)
All 4 states posted **negative profit in every year (2014–2017)** due to **32.5%–39.0% average discounts**:
* **Texas (-$25,729 | 37.0% avg discount):** Binders (-$14,705) & Appliances (-$6,147).
* **Ohio (-$16,971 | 32.5% avg discount):** Machines (-$11,771), Phones (-$2,779) & Tables (-$2,715).
* **Pennsylvania (-$15,560 | 32.9% avg discount):** Binders (-$4,571), Phones (-$3,607) & Bookcases (-$2,897).
* **Illinois (-$12,608 | 39.0% avg discount):** Binders (-$7,204) & Tables (-$4,310).
