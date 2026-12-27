# SQL-Project---Zomato-Sales-Analysis


This project involves analyzing a Zomato sales database containing data on customers, orders, 
restaurants, employees, and food items. The goal is to perform various SQL queries to extract 
and analyze data, providing insights and helping students develop their SQL skills through 
practical application.

## 📌 Project Overview

1. **Data Exploration:** Explored Zomato's relational database containing customers, restaurants, food items, employees, orders, and payments.

2. **Customer Analysis:** Identified top customers, frequent customers, and customer ordering patterns.

3. **Restaurant Analysis:** Analyzed restaurant ratings, revenue performance, and food item diversity.

4. **Sales Analysis:** Calculated total revenue, popular food items, payment methods, and monthly order trends.

5. **Delivery Performance:** Evaluated delivery time, employee ratings, and weekday versus weekend order patterns.

**Objective:** To strengthen SQL skills and generate meaningful business insights using MySQL.



### 📊 Database Overview
- Total Tables: 7
- Database Type: Relational Database
- SQL Tool: MySQL
- Project Domain: Zomato-Sales-Analysis


## 🗄️ Database Schema

This project uses a relational database consisting of **7 tables**:

### 1. Customer
- customer_id (Primary Key)
- customer_name
- contact_number
- address

### 2. Restaurant
- restaurant_id (Primary Key)
- restaurant_name
- location
- rating

### 3. Foods
- food_id (Primary Key)
- food_name
- price_per_unit

### 4. Zomato Employee
- employee_id (Primary Key)
- employee_name
- emp_contact_number
- employee_avg_rating

### 5. Order Detail
- order_id (Primary Key)
- customer_id (Foreign Key)
- restaurant_id (Foreign Key)
- employee_id (Foreign Key)
- order_status
- order_time
- delivered_time

### 6. Order Food
- order_food_id (Primary Key)
- order_id (Foreign Key)
- customer_id (Foreign Key)
- restaurant_id (Foreign Key)
- food_id (Foreign Key)
- quantity
- employee_id (Foreign Key)

### 7. Payment Table
- transaction_id (Primary Key)
- order_id (Foreign Key)
- payment_type
- payment_status

### 🔗 Table Relationships
- Customer → Order Detail
- Restaurant → Order Detail
- Zomato Employee → Order Detail
- Order Detail → Order Food
- Foods → Order Food
- Restaurant → Order Food
- Customer → Order Food
- Zomato Employee → Order Food
- Order Detail → Payment Table


### (A) Customer Analysis 

#### Q1 List the top 3 customers who have placed the highest number of orders. 
### Answer
select cu.customer_id,
       cu.customer_name,
      count(distinct ordd.order_id) as total_orders 
from customer as cu
inner join order_detail as ordd
on cu.customer_id = ordd.customer_id 
group by cu.customer_id,
         cu.customer_name
order by total_orders desc
limit 3;

#### SQL Concepts Used

inner_join,
aggregate_fuction 'count'
group_by,
order_by,
limit

### .Q2 Calculate the average order amount for each customer. Order by average order amount in descending order.
### Answer

 with summary as(
        select 
		    orfd.order_id,
            cu.customer_id,
            cu.customer_name,
       sum(fd.price_per_unit*orfd.quantity) as order_amount
from order_food as orfd
inner join foods as fd
on orfd.food_id = fd.food_id 
inner join customer as cu
on orfd.customer_id = cu.customer_id 
group by   cu.customer_id,
           orfd.order_id,
		   cu.customer_name)
         select customer_id,
                customer_name,
                avg(order_amount) as avg_order_amount
                from summary
                group by customer_id,
						 customer_name
                         order by avg_order_amount desc
#### SQL Concepts Used
**CTE 
**inner_join with 3 tables
**sum()
**avg()
**group_by()
**order_by()


### 3. Identify the most frequent customer for each restaurant. 
### Answer

WITH customer_orders AS (
    SELECT
        orfd.restaurant_id,
        res.restaurant_name,
        cu.customer_id,
        cu.customer_name,
        COUNT(DISTINCT orfd.order_id) AS total_orders
    FROM order_food AS orfd
    INNER JOIN restaurant AS res
        ON orfd.restaurant_id = res.restaurant_id
    INNER JOIN customer AS cu
        ON orfd.customer_id = cu.customer_id
    GROUP BY
        orfd.restaurant_id,
        res.restaurant_name,
        cu.customer_id,
        cu.customer_name
),
ranked_customers AS (
    SELECT
        *,
        DENSE_RANK() OVER (
            PARTITION BY restaurant_id
            ORDER BY total_orders DESC
        ) AS customer_rank
    FROM customer_orders
)
SELECT
    restaurant_id,
    restaurant_name,
    customer_id,
    customer_name,
    total_orders
FROM ranked_customers
WHERE customer_rank = 1
ORDER BY restaurant_id;

#### SQL Concepts Used
*CTE
*inner_join
*Dense_rank
*where
*Group_by
*order_by

### (B) Restaurant Analysis

### Q4. Find the restaurant that has received the highest average rating. 
### Answer
select restaurant_id,
       restaurant_name,
       max(rrating) as highest_avg_rating
from restaurant 
group by restaurant_id,
         restaurant_name
order by highest_avg_rating desc
limit 1;

#### SQL Concepts Used
max,
group_by,
order_by,
limit

### Q5 Find the second highest revenue-generating restaurant. 
### Answer

select 
res.restaurant_id,
         res.restaurant_name,
         sum(fd.price_per_unit * orfd.quantity) as revenue
from order_food as orfd
inner join foods as fd 
on orfd.food_id = fd.food_id 
inner join restaurant as res
on orfd.restaurant_id = res.restaurant_id 
group by res.restaurant_id,
         res.restaurant_name
order by revenue desc
limit 1 
offset 1

#### SQL Concepts Used
* inner_join with two_tables
* sum()
* group_by
* order_by
* limit
* offset

### 6. Find the restaurant with the most diverse menu (i.e., the highest number of food items).
### Answer
select
	  res.restaurant_id,
      res.restaurant_name,
    count(distinct orfd.order_id) as total_food_iteams
from order_food as orfd
inner join foods as fd
on orfd.food_id = fd.food_id
inner join restaurant as res
on orfd.restaurant_id = res.restaurant_id
group by res.restaurant_id,
         res.restaurant_name
order by  total_food_iteams desc
limit 1;
#### SQL Concepts Used
*inner_join with 3 tables
*count()
*group_by()
*order_by()
*limit

### (C) Sales & Revenue

### 7. Calculate the total revenue generated by each food item. Display food_id, food_name 
### and Total revenue ordered by total revenue in descending order. 
### Answer

select fd.food_id,
        fd.food_name,
       sum(fd.price_per_unit*orfd.quantity) as total_revenue
from foods as fd
inner join order_food as orfd
on fd.food_id = orfd.food_id
group by fd.food_id,
         fd.food_name
order by total_revenue desc;

#### SQL Concepts Used

inner_join
on
group_by
order_by

### Q8. Find the 5 most popular food items based on the quantity sold. 
### Answer

select fd.food_id,
       fd.food_name,
	   sum(orfd.quantity) as total_quantity_sold
from order_food as orfd
inner join foods as fd
on orfd.food_id = fd.food_id 
group by fd.food_id,
          fd.food_name
order by total_quantity_sold desc
limit 5;

#### SQL Concepts Used
* sum()
* inner_join
* group_by
* order_by
* limit


### Q9. Determine the month with the highest number of total orders placed.
### Answer

select  
      monthname(order_time),
      count(order_id) as total_orders
from order_detail 
group by 
        monthname(order_time) 
order by total_orders desc
limit 1;

#### SQL Concepts Used
*month_name()
*count()
*group_by()
*order_by
*limit


### Q10. List the top 5 most expensive food items. Display food_id, food_name, and #price_per_unit for all food items with the highest 5 prices.
### Answer

select food_id,
	    food_name,
        price_per_unit
from foods 
order by price_per_unit desc 
limit 5 ;
#### SQL Concepts Used
*order_by desc
*limit

### Q11 Calculate total payment amount for each payment type. 
### Answer

select 
       payment_type,
       sum(fd.price_per_unit*ordd.quantity ) as total_payment_amount
from order_food as ordd
inner join foods as fd
on ordd.food_id = fd.food_id
inner join payment_table as pay 
on ordd.order_id = pay.order_id
group by   
          payment_type
order by total_payment_amount desc
#### SQL Concepts Used
*sum()
*inner_jon
*group_by
*order_by desc

### (D) Order Analysis

### Q12 List all orders from order_detail that were delivered in under 30 minutes. 
### Answer

select  
        order_id,
        timestampdiff(minute,order_time,delivered_time) as delivered_time
from order_detail
where 
     timestampdiff(minute,order_time,delivered_time) <30;

#### SQL Concepts Used
timestampdiff()
where

### Q13 Calculate the total number of orders placed on weekends.
### Answer

SELECT 
     dayname(order_time) as day,
    COUNT(DISTINCT order_id) AS total_weekend_orders
FROM order_detail
WHERE DAYOFWEEK(order_time) IN (1, 7)
group by  dayname(order_time) ;

#### SQL Concepts Used
*day_name()
*count()
where()
group_by()


### (E)  Delivery Performance

### Q14. List the top 3 Zomato employees with the highest average delivery ratings.
### Answer

select employee_id,
       employee_name,
       employee_avg_rating
from zomato_employee
order by employee_avg_rating desc
limit 3;
#### SQL Concepts Used
*order_by_desc
limit

### Q15. Calculate the average delivery time (in minutes) for orders placed on weekdays versus weekends.*/
### Answer

SELECT 
    CASE
        WHEN DAYOFWEEK(order_time) IN (1 , 7) THEN 'Weekend'
        ELSE 'Weekday'
    END AS day_type,
    COUNT(DISTINCT order_id) AS total_orders
FROM
    order_detail
GROUP BY day_type;
#### SQL Concepts Used
*Case When()
*Dayofweek()
*count Distinct()
*Group_by
