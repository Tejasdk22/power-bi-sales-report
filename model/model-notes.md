# Data Model

Recommended Power BI relationships:

- `fact_orders[customer_id]` many-to-one `dim_customers[customer_id]`
- `fact_orders[product_id]` many-to-one `dim_products[product_id]`
- `mart_daily_sales[region]` many-to-one `dim_customers[region]` only if using a dedicated region dimension later

For a clean star schema, import:

- `fact_orders.csv`
- `dim_customers.csv`
- `dim_products.csv`
- `mart_daily_sales.csv`

Use `fact_orders` for order-level measures and `mart_daily_sales` for daily regional trend visuals.
