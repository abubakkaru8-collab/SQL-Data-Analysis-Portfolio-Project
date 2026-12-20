# SQL Data Analysis Portfolio Project

SQL analysis of a sample sales dataset in MySQL: 30 orders, 10 products, 5 categories and 4 regions.

**Author:** Osman

## Highlights

- Total sales: **4,849.50** across **30** orders (average 161.65)
- Top region: **North**, 2,193.00 (45.2%)
- Top product by sales value: **Laptop**, 2,620.00
- Top category: **Electronics**, 3,532.50 (72.8%)

## Skills demonstrated

Table creation, `SELECT`, `WHERE`, `ORDER BY`, `SUM`, `COUNT`, `GROUP BY`, `JOIN` and `LIMIT`.

## Repository contents

| Path | Description |
|---|---|
| [SQL_Data_Analysis_Portfolio_Project.pdf](SQL_Data_Analysis_Portfolio_Project.pdf) | Project report with findings and charts |
| [SQL_Queries.sql](SQL_Queries.sql) | Setup and analysis script |
| [Screenshots/](Screenshots/) | MySQL Workbench captures |
| README.md | This overview |

## How to run

1. Open `SQL_Queries.sql` in MySQL Workbench.
2. Execute the whole script. It creates `analytics_db` if needed.

> **Warning:** the script drops and recreates the `sales` and `products` tables in `analytics_db`.

## Data model

- `sales`: `order_id` (PK), `customer_name`, `region`, `product_id`, `product_name`, `sales_amount`
- `products`: `product_id` (PK), `product_name`, `category`

The tables join on `product_id`.

## Results

### Sales by region

| Region | Orders | Sales |
|---|---:|---:|
| North | 8 | 2,193.00 |
| East | 7 | 1,216.50 |
| West | 7 | 720.50 |
| South | 8 | 719.50 |

### Sales by category

| Category | Orders | Sales |
|---|---:|---:|
| Electronics | 12 | 3,532.50 |
| Office Equipment | 3 | 545.00 |
| Furniture | 3 | 445.00 |
| Accessories | 6 | 267.00 |
| Stationery | 6 | 60.00 |

## Screenshots

### All records
![All sales records](Screenshots/01_select_all_records.png)

### Selected columns
![Product and sales amount](Screenshots/02_select_product_and_sales.png)

### Sales by region
![Total sales by region](Screenshots/03_total_sales_by_region.png)

### Top-selling product
![Top-selling product](Screenshots/04_top_selling_product.png)

The top-product capture shows an earlier query that joins on `product_name`. The final script joins on `product_id` and returns the same result.

## Limitations

- The data is a small illustrative sample with no dates, quantities or stated currency.
- No foreign key is declared, and `product_name` is duplicated across both tables.
