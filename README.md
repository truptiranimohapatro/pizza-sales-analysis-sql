
# 🍕 Pizza Sales Analysis | MySQL Project

A SQL-based data analytics project focused on analyzing pizza sales performance, revenue distribution, and product-level trends using MySQL.

---

## 🎯 Project Overview

This project focuses on analyzing pizza sales data using MySQL to extract meaningful business insights and evaluate product performance.

The analysis uses SQL queries to calculate revenue, compare pizza categories, and identify the top 3 pizza types based on revenue within each category.

## 📊 Project Objectives

- Calculate sales and revenue metrics.
- Analyze customer ordering patterns.
- Identify best-selling pizzas.
- Compare pizza categories.
- Apply advanced SQL concepts to solve business problems.

---

## 🔍 SQL Analysis

### Top 3 Pizza Types by Revenue in Each Category

**Business Question:** Which are the top 3 pizza types based on revenue for each pizza category?

**Analysis Approach:**
- Joined `pizza_types`, `pizzas`, and `order_details` tables.
- Calculated revenue using quantity multiplied by pizza price.
- Grouped revenue by pizza category and pizza name.
- Used the `RANK()` window function to rank pizza types.
- Applied `PARTITION BY` to rank products within each category.
- Filtered the top 3 ranked pizza types.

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

The project uses raw pizza sales data stored in CSV format.

**Dataset Folder:** `Dataset/Raw_Data/`

Tables used in the current analysis:
- `pizza_types` 
- `pizzas` 
- `order_details` 
- `order`

---

📊 Business Questions & Solutions

Q1. Retrieve the Total Number of Orders Placed

SQL Query

---

## 👩‍💻 Author

**Trupti Rani Mohapatro**

Aspiring Data Analyst | Excel | Power BI | MySQL | Python

🔗 GitHub: (https://github.com/truptiranimohapatro)

🔗 LinkedIn: (https://www.linkedin.com/in/trupti-rani-mohapatro-99545a36a/?isSelfProfile=true)

---

⭐ If you find this project useful, consider giving it a star!

