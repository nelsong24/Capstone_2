# Capstone_2
# NY/NJ Store Sales Analysis

A Python and pandas analysis of retail store sales for the New York and New Jersey sales territories, covering January 2022 to December 2025. The project looks at which stores perform best, how revenue changed month to month, and which product categories drive sales.

## Questions Answered

- Who are the territory managers for the NY/NJ sales territories, and which stores (ID and city) belong to each?
- What is the monthly total revenue for in-store sales in each territory over the full period?
- How do the stores rank within each territory, and which are the top performers?
- How do sales and transaction counts break down by product category each month?
- Who are the top customers among rewards members?

## Key Findings

- **Total sales:** about $9.5M across 28 stores (16 in New Jersey, 12 in New York).
- **Top performers:** Newark ($623K) and Trenton ($598K) in New Jersey, and New York ($622K) and Rochester ($607K) in New York. Each sells roughly double a typical store.
- **Everyone else is closely bunched:** the remaining stores total between about $262K and $334K, so mid-table rankings are near ties.
- **Paterson (NJ) is an outlier:** about $67K in total. Its sales are normal in 2022, then nearly stop, with no sales after November 2024. This looks like a store that stopped reporting, not poor performance.
- **Technology & Accessories is about 71% of sales.** Laptops are about half of that category.
- **Revenue grew in two steps, not steadily:** $1.57M (2022), $2.26M (2023), $2.26M (2024), $3.42M (2025).
- **Growth came from volume, not price:** Technology transactions rose from 2,238 to 5,177 while the average sale stayed around $457 to $479.

### Recommendation

Focus attention on the four top-performing stores instead of spreading effort across the 24 others in two states. It would most likely cost less, since there are only four stores to support.

## Data

| File | Description | Key columns |
| --- | --- | --- |
| `StoreSales.csv` | One row per sale (about 335,000 rows) | Transaction Date, Store ID, RewardsID, Prod Num, Sale Amount |
| `StoreDetail.csv` | One row per store | Store Location, State, Store ID, Territory Manager, Region, Region Director |
| `Products.csv` | One row per product | Prod Num, Product, CategoryID, SubcategoryID |
| `ProductCategories.csv` | Category and subcategory lookup | CategoryID, Category, SubcategoryID, Subcategory |
| `customer_list.csv` | Customer records (pipe-delimited) | cust_id, date, time, name, email, phone, sms-opt-out |

`customer_list.csv` uses `|` as its separator, so it is loaded with `pd.read_csv("customer_list.csv", sep="|")`.

## Tools

- Python
- pandas
- matplotlib
- Jupyter Notebook

## How to Run

1. Put the CSV files in the same folder as the notebook.
1. Install the requirements: `pip install pandas matplotlib jupyter`
1. Open the notebook with `jupyter notebook` and run the cells from top to bottom (Run All).

## Method Overview

```python
import pandas as pd

stores = pd.read_csv("StoreDetail.csv")
store_sales = pd.read_csv("StoreSales.csv", parse_dates=["Transaction Date"])

# Keep the NY/NJ stores and attach store details to each sale
ny_nj = stores[stores["State"].isin(["New York", "New Jersey"])]
ny_nj_sales = store_sales.merge(ny_nj, on="Store ID")

# Monthly revenue per territory
ny_nj_sales["Month"] = ny_nj_sales["Transaction Date"].dt.to_period("M")
monthly = ny_nj_sales.pivot_table(
    index="Month", columns="Territory Manager", values="Sale Amount", aggfunc="sum"
)

# Total sales per store, ranked within each territory
store_totals = (
    ny_nj_sales.groupby(["Territory Manager", "Store ID", "Store Location"])["Sale Amount"]
    .sum()
    .reset_index()
)
store_totals["Rank"] = (
    store_totals.groupby("Territory Manager")["Sale Amount"].rank(ascending=False).astype(int)
)
```

## Data Notes

- **Category join:** `ProductCategories.csv` lists each category once per subcategory. Merging it on `CategoryID` alone repeats every sale once per subcategory and inflates category revenue and counts (for example 7x for Technology). Reduce it to one row per category first:Python  cts = product_categories[["CategoryID", "Category"]].drop_duplicates()
  product_sales = store_sales.merge(products, on="Prod Num").merge(cts, on="CategoryID")A good check is that `len(product_sales)` equals `len(store_sales)` after the merge.
- **2023 and 2024 look nearly identical:** annual revenue differs by about 0.2%, every store, product and amount combination from 2023 appears again in 2024, and some monthly totals match across years. The flat 2024 may reflect how the data was built, so it is worth verifying with the data source.
- **Paterson's 2023 and 2024 totals are identical** ($6,672.46 each), which also suggests a data issue.
- **No online/in-store flag:** every sale has a Store ID, so all sales are treated as in-store.

## Author

[Nelson Goodman]
