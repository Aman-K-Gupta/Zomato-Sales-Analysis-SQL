# Zomato Sales Analysis using MySQL

## Project Overview
This project analyzes a relational food delivery database (`zomatodb`) containing customer, restaurant, delivery partner, food item, order, and payment records. Using MySQL, 15 business queries were written to evaluate customer order behavior, restaurant revenue performance, delivery efficiency, menu diversity, and payment mode distribution.

## Database Schema
The database consists of 7 interconnected tables:
- `customer` – Customer profiles and location details
- `restaurant` – Restaurant names, locations, and average ratings
- `zomato_employee` – Delivery partner details and average delivery ratings
- `foods` – Food menu items and unit prices
- `order_detail` – Order timestamps, delivery timestamps, and order status
- `order_food` – Line-item order quantities linking orders, restaurants, and food items
- `payment_table` – Payment methods (`COD`, `Internet Banking`) and payment status

![Database Schema](Zomatadf_Schema.PNG)

## Key Business Areas Covered
1. **Customer Analytics:** Top ordering customers, average order value per customer, and repeat restaurant preferences.
2. **Revenue & Product Performance:** Item-level revenue ranking, second-highest revenue-generating restaurant, top-selling food items by quantity, and top 5 price tiers.
3. **Delivery & Operations:** Orders delivered under 30 minutes, top-rated delivery partners, peak ordering month, weekend vs. weekday order volume, and average delivery time comparison.
4. **Menu & Payments:** Most diverse restaurant menu (`COUNT(DISTINCT food_id)`) and total collection by payment method.

## SQL Concepts & Techniques Used
- Multi-table `INNER JOIN`s across 3+ tables
- Aggregations (`SUM`, `COUNT`, `AVG`, `COUNT(DISTINCT)`) with `GROUP BY` and `ORDER BY`
- Date & Time functions (`TIMESTAMPDIFF`, `MONTHNAME`, `DAYOFWEEK`)
- Conditional logic (`CASE WHEN ... THEN ... ELSE ... END`)
- Subqueries and Window Functions (`ROW_NUMBER()`, `DENSE_RANK()`)
- Pagination (`LIMIT` and `OFFSET`)

## Files in Repository
- `zomatodb.sql` – Database schema creation and sample data insertion script
- `zomato_analysis_queries.sql` – Complete SQL solutions for all 15 business questions
- `Zomato_sales_problem_statement.pdf` – Project problem statement
- `Zomatadf_Schema.PNG` – Entity-Relationship (ER) diagram
