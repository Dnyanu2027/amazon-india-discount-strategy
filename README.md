# Amazon India: Discount Strategy Analysis

> **Business question:** A category manager must cut the discount budget without losing sales. Where is the discount too deep, and what should the cap be for each category?

![Dashboard](<img width="1323" height="727" alt="Screenshot 2026-12-08 200456" src="https://github.com/user-attachments/assets/83613fcb-1df2-4ea2-ba8a-cecc7bed0bef" />)

---

## Project Overview

This project analyses **1,348 Amazon India products** (after cleaning) to find the discount level beyond which extra discount stops helping demand. The analysis is done in Python (pandas, matplotlib, seaborn) and the results are presented in a Power BI dashboard.

**Four questions answered**

1. Which categories discount deepest, and do they get more demand?
2. Is there a discount range where demand jumps, and a point where extra discount stops helping?
3. Do heavily discounted products get lower ratings?
4. Which products are over-discounted?

---

## Key Findings

| Finding | Evidence |
|---|---|
| Computers & Accessories discount deepest | Median discount 56%, vs 52% for Electronics and 42% for Home & Kitchen |
| Demand peaks at **20-40%** discount, then falls | Median `rating_count`: 7,235 at 20-40% vs 3,201 at 40-60% |
| Deeper discount is linked to slightly lower ratings | Average rating falls from 4.16 (0-20%) to 4.03 (80%+); correlation = -0.16 |
| **73 products (5.4%)** are over-discounted | Discount above 60%, rating count below category median, and rating below 4.0 |
| Many products sit above the recommended ceiling | Electronics 65.7%, Home & Kitchen 52.8%, Computers & Accessories 40.8% |

### Recommended discount ceilings

| Category | Ceiling | Median discount today | Products above ceiling |
|---|---|---|---|
| Electronics | **40%** | 52% | 322 (65.7%) |
| Home & Kitchen | **40%** | 42% | 236 (52.8%) |
| Computers & Accessories | **60%** | 56% | 152 (40.8%) |
| Other categories | No change | n/a | Too few products to set a ceiling |

**Suggested rollout:** start with the 73 over-discounted products, then bring other products above the ceiling down step by step while watching rating counts.

---

## Method

1. **Clean:** remove `₹`, `,` and `%` symbols and convert to numbers; drop 3 rows with invalid ratings; remove 114 duplicate `product_id` rows (keep first). Check that stated discount % matches the prices (max gap 0.5 points).
2. **Feature engineering:** `main_category`, `sub_category`, `discount_amount`, `discount_band` (0-20, 20-40, 40-60, 60-80, 80%+), `price_band`.
3. **Demand proxy:** `rating_count` is used because it is the only demand-like column. **Median** is used instead of mean because a few products have very large rating counts (60-80% band: mean 22,257 vs median 4,270).
4. **Ceiling rule:** for each of the 3 large categories, the ceiling is the highest discount band that still keeps at least **60% of peak demand**. Bands with fewer than 20 products are ignored.
5. **Over-discounted flag:** discount above 60% **and** rating count below the category median **and** rating below 4.0.
6. **Dashboard:** KPI cards, median discount by category, median demand by discount band, ceiling table, discount vs rating scatter and over-discounted product list, with a category slicer.

---

## Limitations

- **`rating_count` is not units sold.** It counts people who left a rating, and older listings collect more ratings. Ideal data: units sold per day, price history and listing age.
- **Correlation, not causation.** Sellers may discount slow products to clear them, or discount popular ones. These are patterns, not proof.
- **Single snapshot** in time; no seasonality.
- **Small groups are unreliable:** categories outside the big three, and Home & Kitchen at 80%+ (6 products).
- **Duplicate product IDs** had different values in some rows; the first was kept.

**Next step to prove the right level:** run an A/B test showing the same product at two discount levels (for example 30% vs 50%) to randomly split customers, then compare units sold and profit.

---

## Repository Structure

```
├── Pricing_Strategy.ipynb          # Full analysis
├── data/
│   └── amazon.csv                  # Raw data (source below)
├── outputs/
│   ├── amazon_cleaned.csv          # Cleaned dataset
│   ├── over_discounted_products.csv
│   └── discount_ceilings.csv
├── dashboard/
│   └── Discount_Strategy.pbix      # Power BI file
├── images/
│   └── dashboard.png
└── README.md
```

## How to Run

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Pricing_Strategy.ipynb
```

Update the file path in the data-loading cell to `data/amazon.csv` before running.

## Tools

Python (pandas, NumPy, matplotlib, seaborn) · Power BI · Jupyter Notebook

## Data Source

Amazon Sales Dataset (Kaggle), 1,465 raw rows covering product prices, discounts, ratings and rating counts.

## Author

**[Dnyaneshwari Madake]** · [LinkedIn](www.linkedin.com/in/dnyaneshwari-madake) · 
