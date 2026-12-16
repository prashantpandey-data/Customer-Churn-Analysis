# Customer Churn Analysis

## Project overview
This project explores customer churn using Python, Pandas, SQLite, SQL, Matplotlib and Seaborn.

## Files
- `Customer_Churn_Analysis.ipynb` — cleaned, runnable analysis notebook.
- `customer_churn_cleaned.db` — cleaned SQLite database with raw backup tables, cleaned tables, a support summary, and a customer-level analysis table.

## How to run
1. Keep the notebook and database in the same folder.
2. Install the libraries if needed:
   `pip install pandas numpy matplotlib seaborn jupyter`
3. Open the notebook in Jupyter Notebook or VS Code.
4. Run all cells from top to bottom.

## Cleaning decisions
- Standardized gender labels (`Men` → `Male`, `Women` → `Female`).
- Corrected `Refferal` to `Referral`.
- Filled missing country only where the location clearly supported a mapping; Kathmandu is mapped to Nepal, Delhi and Telangana to India.
- Renamed `name` to `customer_name` and `state` to `state_or_city` because the source contains Kathmandu.
- Removed `pincode` and `col_1` from cleaned tables because they are entirely empty.
- Retained support comments and all support records. Repeated customer IDs are not automatically deleted because the records can represent different support events.
- Aggregated support records by customer before joining to the subscription/customer data.

## Important limitation
The supplied data has 21 customers/subscriptions and 9 support records. Treat the results as a small-sample demonstration, not as statistically generalizable business conclusions. Monthly revenue at risk is the sum of monthly charges for churned customers, not lifetime revenue loss.
