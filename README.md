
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

![Total Orders](screenshots/Query_Result-1.jpg)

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

![Total Orders](screenshots/Query_Result-2.jpg)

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

![Total Orders](screenshots/Query_Result-3.jpg)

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

![Total Orders](screenshots/Query_Result-4.jpg)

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

![Total Orders](screenshots/Query_Result-5.jpg)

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

![Total Orders](screenshots/Query_Result-6.jpg)

---


## 👩‍💻 Author

**Trupti Rani Mohapatro**

🔗 [LinkedIn](https://www.linkedin.com/in/trupti-rani-mohapatro-99545a36a/?isSelfProfile=true) | 💻 [GitHub](https://github.com/truptiranimohapatro)
