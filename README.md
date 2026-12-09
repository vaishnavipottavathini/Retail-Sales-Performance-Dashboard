# Retail Sales Performance Dashboard

**Business Problem:** Which products, regions, and months bring in the most profit, and which lose money?

![Retail Sales Performance Dashboard](dashboard.png)

## Dataset & Tools
- **Dataset:** Kaggle *Sample - Superstore* (`Sample - Superstore.csv` → `Superstore_Cleaned.csv`, 9,993 rows covering `2014-01-03` to `2017-12-30`)
- **Tools:** Data cleaning & audit + **Power BI Desktop** (`Retail_Sales_Dashboard.pbix`)

---

## Steps Completed

### 1. Data Cleaning
- Removed **1 duplicate row** (matching across all transaction fields except `Row ID`, `Order ID: US-2014-150119`), reducing the dataset from `9,994` to `9,993` rows.
- Confirmed **0 cancelled orders** (all `Quantity` and `Sales` values are positive) and **0 missing values** across all 21 columns.
- Standardized `Order Date` and `Ship Date` to `YYYY-MM-DD` for consistent date-hierarchy analysis in Power BI.

### 2. Revenue, Profit & Profit Margin by Category and Region
Overall performance: **$2,296,919.49** Total Revenue | **$286,409.08** Total Profit | **12.47%** Profit Margin.

| Category | Total Revenue | Total Profit | Profit Margin |
| :--- | ---: | ---: | ---: |
| Technology | $836,154.03 | $145,454.95 | 17.40% |
| Office Supplies | $719,047.03 | $122,490.80 | 17.04% |
| Furniture | $741,718.42 | $18,463.33 | 2.49% |

| Region | Total Revenue | Total Profit | Profit Margin |
| :--- | ---: | ---: | ---: |
| West | $725,457.82 | $108,418.45 | 14.94% |
| East | $678,499.87 | $91,534.84 | 13.49% |
| South | $391,721.91 | $46,749.43 | 11.93% |
| Central | $501,239.89 | $39,706.36 | 7.92% |

### 3. Monthly Sales Trend & Peak Seasons
- Built a monthly sales trend line (`Order Date` by Year and Month) showing clear Q4 seasonality every year, peaking in **November** and **December** (with a secondary spike in **September**) and dipping sharply in **January** and **February**.

### 4. Top 10 Loss-Making Products & Why They Lose Money
1. **Cubify CubeX 3D Printer Double Head Print** (`-$8,879.97`, 53.3% avg discount)
2. **Lexmark MX611dhe Monochrome Laser Printer** (`-$4,589.97`, 40.0% avg discount)
3. **Cubify CubeX 3D Printer Triple Head Print** (`-$3,839.99`, 50.0% avg discount)
4. **Chromcraft Bull-Nose Wood Oval Conference Tables & Bases** (`-$2,876.12`, 28.0% avg discount)
5. **Bush Advantage Collection Racetrack Conference Table** (`-$1,934.40`, 35.0% avg discount)
6. **GBC DocuBind P400 Electric Binding System** (`-$1,878.17`, 45.0% avg discount)
7. **Cisco TelePresence System EX90 Videoconferencing Unit** (`-$1,811.08`, 50.0% avg discount)
8. **Martin Yale Chadless Opener Electric Letter Opener** (`-$1,299.18`, 10.0% avg discount)
9. **Balt Solid Wood Round Tables** (`-$1,201.06`, 20.0% avg discount)
10. **BoxOffice By Design Rectangular and Half-Moon Meeting Room Tables** (`-$1,148.44`, 48.3% avg discount)

**Why they lose money:** These products lose money primarily because of steep discounting—loss-making transactions in the dataset carry an average discount of **48.10%** compared to **8.14%** on profitable orders, wiping out margins on expensive printers, machines, and bulky conference tables.

---

## Three Key Findings

1. **Technology drives profit while Furniture drags margins down:** Technology leads with **$145,454.95** in profit (**17.40%** margin) alongside Office Supplies (**$122,490.80**, **17.04%** margin), whereas Furniture generates **$741,718.42** in revenue but only **$18,463.33** in profit (**2.49%** margin) due to losses in **Tables (-$17,725.48)** and **Bookcases (-$3,472.56)**.
2. **West is the most profitable region while Central suffers from heavy discounting:** West delivers the highest profit (**$108,418.45**, **14.94%** margin), whereas Central sells more than South (**$501,239.89** vs. **$391,721.91**) yet finishes last in profit (**$39,706.36**, **7.92%** margin) because Central's average discount (**24.04%**) is more than double West's (**10.93%**).
3. **Revenue peaks sharply in Q4 (Nov–Dec) and drops in Jan–Feb:** Across all four years, **November ($352,461.07)**, **December ($325,293.50)**, and **September ($307,649.95)** are the highest-revenue months—led by **November 2017 ($118,447.83)**—while **February ($59,751.25)** and **January ($94,924.84)** are consistently the slowest.
