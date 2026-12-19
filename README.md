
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

### Q1. Retrieve the Total Number of Orders Placed

#### SQL Query

```sql
SELECT COUNT(*) AS Total_Orders
FROM orders;
```

#### 🔗 Output

![Total Orders](screenshots/q1-total-orders.png)

---

## 👩‍💻 Author

**Trupti Rani Mohapatro**

🔗 [LinkedIn](https://www.linkedin.com/in/trupti-rani-mohapatro-99545a36a/?isSelfProfile=true) | 💻 [GitHub](https://github.com/truptiranimohapatro)
