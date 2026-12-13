
Vehicle Sales Analysis: Excel Dashboard

An end-to-end Excel analysis of ~548,000 used-vehicle sales records: data cleaning, outlier handling, pivot tables and an interactive-style dashboard that answers what sold, when, and at what price compared with market value.

![Vehicle Sales Dashboard]<img width="1173" height="801" alt="dashboard" src="https://github.com/user-attachments/assets/8e0405d1-fc40-481d-96bd-7efdccf0267e" />


**Tools**: Microsoft Excel (formulas, filters, Find & Replace, pivot tables, pivot charts)

**Data**: [Vehicle Sales Data by Syed Anwar on Kaggle]([ADD-KAGGLE-LINK-HERE](https://www.kaggle.com/datasets/syedanwarafridi/vehicle-sales-data)). See the dataset page for its license.

**Period covered:** Dec 16, 2014 – Jul 21, 2015

---

## Business questions

1. How do sales records change by month?
2. Which makes and models sell the most?
3. How does the average selling price differ by body type?
4. How close do vehicles sell to market value (MMR), and does that change with vehicle age?

---

## Data

The raw file contained **558,837 records** and 16 columns: year, make, model, trim, body, transmission, VIN, state, condition, odometer, color, interior, seller, MMR (market value estimate), selling price and sale date.

After cleaning, **548,253 records** remain (548,048 inside the Dec 2014 – Jul 2015 analysis window).

---

## Data cleaning

Every step below was logged with the number of affected rows. Original data was kept untouched in a separate file.

### 1. Duplicates
Checked for duplicate rows across all columns: **none found**.

### 2. Missing values

| Column | Blanks found | Action |
|---|---|---|
| Make / Model / Trim (same rows) | ~10,300 | Removed rows (10,301 in total): the vehicle cannot be identified |
| Selling price / Sale date (same rows) | 12 | Removed rows: both fields are essential |
| Transmission | 63,590 | Replaced with "Unknown" |
| Body | 2,894 | Replaced with "Unknown" |
| Trim | 350 | Replaced with "Unknown" |
| Model (Make present) | 98 | Replaced with "Unknown" |
| Color | 734 blank + 24,487 "—" placeholders | Replaced with "Unknown" (25,221 total) |
| Interior | 734 blank + 16,693 "—" placeholders | Replaced with "Unknown" (17,427 total) |
| Odometer | 90 | Left blank, excluded from mileage averages |
| Condition | 11,707 | Left blank, excluded from condition averages |

*(Counts are as recorded when each step was applied. A few rows were removed in later steps, so final totals can be slightly lower.)*

### 3. Misaligned rows
**26 rows** had values shifted into the wrong columns (for example transmission in the VIN column, VIN in the State column, odometer in the Color column), caused by malformed CSV rows. They were removed.

### 4. Outliers

**Year:** model years range from 1984 to 2015. No outliers.

**Odometer** (invalid values set to blank, rows kept):
- 999,999 miles (69 rows): placeholder value.
- 10 miles or fewer (1,379 rows): treated as invalid. For example, 1,249 rows showed exactly 1 mile, including 1990 model-year cars.
- Above 500,000 miles (9 rows, up to 980,113): treated as impossible.
- Blank odometer cells after cleaning: **1,387** (0.25% of rows).

**Selling price vs. market value (MMR).** I created `Price_to_MMR = Sellingprice ÷ Mmr` to find inconsistent pairs:
- **239 rows removed** where the selling price was below 10% of MMR (for example $1 sales on cars worth $20,000).
- **6 rows removed** where MMR was plausible (≥ $2,000) but the price was more than 5× higher (for example a 2012 Nissan Versa at $27,500 vs MMR $3,250), likely price entry errors.
- **201 rows kept, MMR cleared** where the MMR was unrealistically low (under $2,000, for example $25) and the selling price looked normal.

### 5. Date conversion
The sale date was stored as text (for example "Thu Dec 18 2014 12:00:00 GMT-0800 (PST)"). It was converted into a real date using a formula, and helper columns were added: `Sale_month`, `Vehicle_age` (sale year − model year) and `Age_group` (0–2, 3–5, 6–9, 10–14, 15+).
Dates run from Dec 16, 2014 to Jul 21, 2015, plus **205 earlier rows (Jan–Feb 2014)**. These are real records but were excluded from the monthly trend.

### 6. Body type grouping
About 48 body-style labels (for example Crew Cab, SuperCab, G Sedan, CTS Coupe) were grouped into 9 categories: Truck, Convertible, Coupe, SUV, Sedan, Wagon, Van/Minivan, Hatchback and Unknown.

### Final row count
**558,837 → 548,253** (10,584 rows removed: ~10,301 unidentifiable vehicles, 12 missing price/date, 26 misaligned, 239 + 6 price errors).

---

## Key findings

**Sales volume**
- **Ford** has the most sales (about 94,000 records), followed by **Chevrolet** (about 60,500) and **Nissan** (about 54,000).
- The best-selling models are the **Nissan Altima** (about 19,300), **Ford F-150** (about 14,500) and **Ford Fusion** (about 12,900).
- Sedans and SUVs make up most of the sales.

**Price by body type (average selling price)**
- Highest: **Convertible ($18,246)**, **Truck ($17,787)**, **Coupe ($16,493)**, **SUV ($16,120)**.
- Lowest: **Hatchback ($10,047)** and **Wagon ($10,155)** (excluding "Unknown", $7,114).

**Price vs. market value**
- On average, vehicles sold for **98.9% of their market value (MMR)**.
- The result is very consistent across vehicle age: **98.6% to 100.2%** in every age group, with the oldest cars (15+ years) selling closest to or slightly above market value.

**Sales by month (Jan–Jun 2015 only, full months)**

| Month | Sales records |
|---|---|
| Jan 2015 | 138,466 |
| Feb 2015 | 159,070 |
| Mar 2015 | 45,168 |
| Apr 2015 | 1,381 |
| May 2015 | 51,278 |
| Jun 2015 | 98,020 |

Headline numbers: **548,048** sales records, **$13,704** average selling price, **67,567 miles** average odometer.

---

## Limitations

- **Uneven coverage in the source data.** December 2014 starts on Dec 16, July 2015 ends on Jul 21 with very few records, and April 2015 has only 1,381 records. The monthly chart shows records available in the dataset and should not be read as true demand or seasonality.
- **"Unknown" categories.** Transmission, body, color and interior have many unrecorded values, so breakdowns by those fields are less reliable.
- **Condition** has about 11,700 blank values and was not used in the dashboard.
- Some thresholds (for example, ratio under 0.10, MMR under $2,000, odometer 10 miles or fewer) are analyst judgment calls and are documented above.

---

## Files

- <img width="1173" height="801" alt="dashboard" src="https://github.com/user-attachments/assets/987f5bbd-efc7-4401-9ec4-4567492b78ba" />`: dashboard screenshot


The full raw dataset is not included because of its size. Download it from Kaggle (link above).
