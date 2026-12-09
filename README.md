# Food Delivery Analytics (SQL)

A food delivery database (restaurants, customers, orders, deliveries, riders) built from scratch in **MySQL**, then queried to answer **20 business questions** about customers, restaurants and riders.

## Data model
5 tables linked by foreign keys: `customers`, `restaurants`, `orders`, `deliveries`, `riders`. The diagram is in `model/zomato_data_model.mwb` (MySQL Workbench). Sample data: 10 customers, 10 restaurants in Mumbai and Delhi, 10 riders, orders from 2023.

<!-- ERD screenshot to add: images/data_model.png -->

## Business questions answered
- **Customers**: favourite dishes, average order value, high-value customers, churn (ordered in 2023 but not in 2024), lifetime value, Gold / Silver segmentation.
- **Restaurants**: revenue ranking within each city, most popular dish per city, cancellation rate, peak day of the week, monthly growth.
- **Operations**: busiest 2-hour time slots, orders never delivered, rider earnings (8% commission), rider ratings based on delivery time, rider efficiency.
- **Trends**: month-over-month sales with `LAG`, seasonal demand per dish.

## SQL skills shown
Database design · Foreign keys · Joins · CTEs · Window functions (`RANK`, `DENSE_RANK`, `LAG`) · `CASE WHEN` · Date and time functions

## Files
| Path | Content |
| --- | --- |
| `sql/zomato_analysis.sql` | Table creation, sample data and the 20 analysis queries |
| `model/zomato_data_model.mwb` | Data model (MySQL Workbench) |

---
**Arnauld Tchuitcha** · Data & Reporting Analyst (Excel · Power BI · SQL · Python)
[More projects on my GitHub profile](https://github.com/arnauldtchuitcha)
