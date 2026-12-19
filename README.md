
# 🍕 Pizza Sales Analysis | MySQL Project

A SQL-based data analytics project focused on analyzing pizza sales performance, revenue distribution, and product-level trends using MySQL.

![Database](https://img.shields.io/badge/Database-MySQL-blue)
![Language](https://img.shields.io/badge/Language-SQL-orange)
![IDE](https://img.shields.io/badge/IDE-MySQL_Workbench-00758F)

---

## 🎯 Project Overview

This project focuses on analyzing pizza sales data using MySQL to extract meaningful business insights and evaluate product performance.

The analysis uses SQL queries to calculate revenue, compare pizza categories, and identify the top 3 pizza types based on revenue within each category.

## 📊 Objectives

- Calculate sales and revenue metrics.
- Analyze customer ordering patterns.
- Identify best-selling pizzas.
- Compare pizza categories.
- Apply advanced SQL concepts to solve business problems.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| MySQL | Database management and data analysis |
| MySQL Workbench | SQL query development and execution |

---

## 💻 SQL Concepts Used

- SELECT Statements
- INNER JOIN
- GROUP BY
- Aggregate Functions (`SUM`)
- Subqueries
- Window Functions (`RANK`)
- PARTITION BY
- ORDER BY
- Revenue Calculation

---

## 📁 Dataset Description

Tables used in the current analysis:
- `pizza_types` 
- `pizzas` 
- `order_details` 
- `order`

---

## 📊 Business Questions & Solutions

### Q1. Retrieve the Total Number of Orders Placed.

#### SQL Query

```sql
SELECT COUNT(*) AS Total_Orders
FROM orders;
```

#### 🔗 Result

![Total Orders](result-screenshots/Query_Result-1.jpg)

---

### Q2. Calculate the total revenue generated from pizza sales.

#### SQL Query

```sql
SELECT ROUND(SUM(order_details.quantity * pizzas.price), 2) AS total_sales
FROM order_details
JOIN pizzas
ON pizzas.pizza_id = order_details.pizza_id;
```

#### 🔗 Result

![Total Revenue](result-screenshots/Query_Result-2.jpg)

---

### Q3. Identify the highest-priced pizza.

#### SQL Query

```sql
select pizza_types.name, pizzas.price
from pizza_types join pizzas
on pizza_types.pizza_type_id = pizzas.pizza_type_id
order by pizzas.price DESC limit 1;
```

#### 🔗 Result

![Highest Priced Pizza](result-screenshots/Query_Result-3.jpg)

---

### Q4. Identify the most common pizza size ordered.

#### SQL Query

```sql
select pizzas.size, count(order_details.order_details_id) as order_count
from pizzas join order_details
on pizzas.pizza_id = order_details.pizza_id
group by pizzas.size order by order_count DESC;
```

#### 🔗 Result

![Most Common Pizza Size](result-screenshots/Query_Result-4.jpg)

---

### Q5. List the top 5 most ordered pizza types along with their quantities.

#### SQL Query

```sql
select pizza_types.name,
sum(order_details.quantity) as quantity
from pizza_types join pizzas
on pizza_types.pizza_type_id = pizzas.pizza_type_id
join order_details
on order_details.pizza_id = pizzas.pizza_id
group by pizza_types.name order by quantity desc limit 5 ;
```

#### 🔗 Result

![Top 5 Most Ordered Pizza Types](result-screenshots/Query_Result-5.jpg)

---

### Q6. Join the necessary tables to find the total quantity of each pizza category ordered.

#### SQL Query

```sql
select pizza_types.category,
sum(order_details.quantity) as quantity
from pizza_types join pizzas
on pizza_types.pizza_type_id = pizzas.pizza_type_id
join order_details
on order_details.pizza_id = pizzas.pizza_id
group by pizza_types.category order by quantity desc;
```

#### 🔗 Result

![Total Quantity by Pizza Category](result-screenshots/Query_Result-6.jpg)

---

### Q7. Determine the distribution of orders by hour of the day.

#### SQL Query

```sql
select hour(order_time) as hour, count(order_id) as order_count from orders
group by hour(order_time);
```

#### 🔗 Result

![Hourly Order Distribution](result-screenshots/Query_Result-7.jpg)

---

### Q8. Join relevant tables to find the category-wise distribution of pizzas.

#### SQL Query

```sql
select category, count(name) from pizza_types
group by category;
```

#### 🔗 Result

![Category-Wise Pizza Distribution](result-screenshots/Query_Result-8.jpg)

---

### Q9. Group the orders by date and calculate the average number of pizzas ordered per day.

#### SQL Query

```sql
select round(avg(quantity),0) from 
(select orders.order_date, sum(order_details.quantity) as quantity
from orders join order_details
on orders.order_id = order_details.order_id
group by orders.order_date) as order_quantity;
```

#### 🔗 Result

![Average Daily Pizza Orders](result-screenshots/Query_Result-9.jpg)

---

### Q10. Determine the top 3 most ordered pizza types based on revenue.

#### SQL Query

```sql
select pizza_types.name, 
sum(order_details.quantity * pizzas.price) as revenue
from pizza_types join pizzas
on pizzas.pizza_type_id = pizza_types.pizza_type_id
join order_details
on order_details.pizza_id = pizzas.pizza_id
group by pizza_types.name order by revenue desc limit 3;
```

#### 🔗 Result

![Top 3 Pizza Types by Revenue](result-screenshots/Query_Result-10.jpg)

---

### Q11. Calculate the percentage contribution of each pizza type to total revenue.

#### SQL Query

```sql
SELECT pizza_types.category,
ROUND(SUM(order_details.quantity * pizzas.price) /
(SELECT SUM(order_details.quantity * pizzas.price)
FROM order_details
JOIN pizzas
ON pizzas.pizza_id = order_details.pizza_id) * 100,2) AS revenue_percentage
FROM pizza_types
JOIN pizzas
ON pizza_types.pizza_type_id = pizzas.pizza_type_id
JOIN order_details
ON pizzas.pizza_id = order_details.pizza_id
GROUP BY pizza_types.category
ORDER BY revenue_percentage DESC;
```

#### 🔗 Result

![Revenue Contribution by Pizza Category](result-screenshots/Query_Result-11.jpg)

---

### Q12. Analyze the cumulative revenue generated over time.

#### SQL Query

```sql
select order_date,
sum(revenue) over(order by order_date) as cum_revenue
from 
(select orders.order_date,
sum(order_details.quantity * pizzas.price) as revenue
from order_details join pizzas
on order_details.pizza_id = pizzas.pizza_id
join orders
on orders.order_id = order_details.order_id
group by orders.order_date) as sales;
```

#### 🔗 Result

![Cumulative Revenue Over Time](result-screenshots/Query_Result-12.jpg)

---

### Q13. Determine the top 3 most ordered pizza types based on revenue for each pizza category.

#### SQL Query

```sql
select name, revenue from 
(select category, name, revenue,
rank() over(partition by category order by revenue desc) as rn
from
(select pizza_types.category, pizza_types.name,
sum((order_details.quantity) * pizzas.price) as revenue
from pizza_types join pizzas
on pizza_types.pizza_type_id = pizzas.pizza_type_id
join order_details
on order_details.pizza_id = pizzas.pizza_id
group by pizza_types.category, pizza_types.name) as a) as b
where rn <= 3;
```

#### 🔗 Result

![Top 3 Pizza Types by Revenue in Each Category](result-screenshots/Query_Result-13.jpg)

---

## 👩‍💻 Author

**Trupti Rani Mohapatro**

🔗 [LinkedIn](https://www.linkedin.com/in/trupti-rani-mohapatro-99545a36a/?isSelfProfile=true) | 💻 [GitHub](https://github.com/truptiranimohapatro)
