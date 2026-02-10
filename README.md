# ETL Pipeline (Task 14) - Customer Churn Dataset

## Objective
Build an ETL pipeline from a Kaggle CSV to clean, transform, split into outputs, and export as CSV/SQLite.

## Folder Structure
- raw/        : original Kaggle file (unchanged)
- processed/  : cleaned master dataset
- output/     : split tables + sqlite database

## ETL Steps
1. Load raw dataset from Kaggle CSV.
2. Create folders: raw/, processed/, output/.
3. Clean missing values + duplicates (checked and handled).
4. Standardize column names and datatypes (onboard_date -> datetime).
5. Create derived columns (avg_purchase_per_year, tenure_group, high_value_customer).
6. Split into outputs (customers, companies, customer_activity).
7. Export outputs to CSV (and SQLite optional).
8. Validate counts before/after transformations.
9. Document steps in README.

## Outputs Generated
- processed/customer_churn_cleaned.csv
- output/customers.csv
- output/companies.csv
- output/customer_activity.csv
- output/etl_outputs.sqlite

## Validation Summary
- Customers rows: 899
- Companies rows: 873
- Activity rows: 900
