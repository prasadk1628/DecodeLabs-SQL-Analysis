# 🗄️ SQL Business Intelligence Analysis on E-Commerce Data

> *SQL is not just a querying language — it is a tool for answering business questions through structured logic.*

This project focuses on performing SQL-based business analysis on an e-commerce transaction dataset using SQLite and Python.

The objective was to transform transactional data into actionable business insights through structured SQL querying techniques such as filtering, aggregation, grouping, sorting, and KPI analysis.

This project was completed as part of the DecodeLabs Data Analytics Internship — Project 3: SQL for Data Analysis. 

---

# 📌 Project Objective

The primary goals of this project were to:

* Build a structured SQL database from cleaned transaction data
* Perform business-focused SQL analysis
* Extract meaningful KPIs using aggregation queries
* Analyze customer purchasing behavior
* Identify revenue trends and product performance
* Apply SQL logic using:

  * `SELECT`
  * `WHERE`
  * `GROUP BY`
  * `ORDER BY`
  * `HAVING`
  * Aggregate Functions

---

# 📊 Dataset Information

| Property      | Detail                             |
| ------------- | ---------------------------------- |
| Dataset Type  | E-Commerce Transaction Data        |
| Records       | 1,200 rows                         |
| Features      | 14 columns                         |
| Database      | SQLite                             |
| Analysis Type | SQL Business Intelligence Analysis |

### Key Columns

* `OrderID` — Unique transaction identifier
* `Date` — Order date
* `Product` — Purchased product category
* `Quantity` — Number of products purchased
* `UnitPrice` — Product price
* `PaymentMethod` — Transaction payment method
* `ReferralSource` — Customer acquisition source
* `ItemsInCart` — Total items in customer cart
* `TotalPrice` — Total transaction value

---

# 🛠️ Tools & Technologies

| Tool             | Purpose                           |
| ---------------- | --------------------------------- |
| Python           | Data handling                     |
| SQLite           | Relational database               |
| Pandas           | SQL query execution & analysis    |
| Jupyter Notebook | Interactive development           |
| GitHub           | Version control & project hosting |

---

# 🧹 Database Preparation

The cleaned dataset from Project 1 was imported into a SQLite database for SQL analysis.

### Preparation Steps

* Loaded cleaned CSV dataset using Pandas
* Created SQLite database connection
* Converted dataframe into SQL table
* Verified successful database creation
* Executed analytical SQL queries using Python

---

# 🗄️ SQL Analysis Performed

## 1. KPI Analysis

Generated core business metrics including:

* Total Orders
* Total Revenue
* Average Order Value

### Key Results

| KPI                 | Value        |
| ------------------- | ------------ |
| Total Orders        | 1,200        |
| Total Revenue       | 1,264,761.96 |
| Average Order Value | 1,053.97     |

---

# 2. High-Value Transaction Analysis

Used SQL filtering techniques to identify premium transactions.

### Query Concepts Used

* `WHERE`
* `ORDER BY`

### Key Findings

* Highest-value transactions involved:

  * premium-priced products
  * combined with maximum purchase quantities
* Tablets, Monitors, Laptops, and Printers generated several top-value transactions

---

# 3. Product Revenue Analysis

Analyzed total revenue contribution by product category using aggregation queries.

### Query Concepts Used

* `GROUP BY`
* `SUM()`
* `ORDER BY`

### Key Findings

| Product | Revenue    |
| ------- | ---------- |
| Chair   | 195,620.11 |
| Printer | 195,612.61 |
| Laptop  | 192,126.56 |
| Tablet  | 186,568.95 |

### Observation

Revenue contribution remained relatively balanced across products, indicating diversified customer demand.

---

# 4. Payment Method Analysis

Analyzed customer payment preferences using grouped SQL queries.

### Key Findings

| Payment Method | Total Orders |
| -------------- | ------------ |
| Online         | 258          |
| Cash           | 246          |
| Credit Card    | 234          |
| Debit Card     | 232          |
| Gift Card      | 230          |

### Observation

Customer transactions were distributed relatively evenly across payment methods, suggesting flexible purchasing behavior.

---

# 5. Monthly Revenue Trend Analysis

Used SQL date extraction functions to analyze time-based revenue trends.

### SQL Concepts Used

* `strftime()`
* `GROUP BY`
* `SUM()`

### Key Findings

* June recorded the highest monthly revenue
* Revenue trends showed significant fluctuations across months
* Potential seasonal purchasing behavior was observed

---

# 6. HAVING Clause Analysis

Used grouped filtering techniques to identify high-performing product categories.

### SQL Concepts Used

* `HAVING`
* `AVG()`
* `GROUP BY`

### Observation

Products with higher average transaction values were successfully identified using post-aggregation filtering logic.

---

# 💡 Key Business Insights

1. Revenue generation is strongly influenced by premium-priced products and higher purchase quantities.

2. Product revenue contribution is diversified, reducing dependence on a single category.

3. Customer purchasing behavior varies significantly across months, indicating possible seasonal demand patterns.

4. Payment method usage is balanced across customers, reducing operational dependency on one payment channel.

5. SQL aggregation and filtering techniques effectively transform raw transactional data into business intelligence insights.

---

# 📌 Business Recommendations

* Focus marketing efforts on premium and high-revenue product categories.
* Investigate the factors contributing to June’s revenue spike.
* Monitor seasonal purchasing trends for inventory planning.
* Develop strategies targeting high-value customers.
* Continue tracking payment behavior to optimize transaction flexibility.

---

# 📸 Screenshots

### SQL Database Preview

![Database Preview](assets/database_preview.png)


### Revenue By Product Query

![Revenue By Product]((assets/revenue_by_product.png)
![Revenue By Product])

### Payment Method Analysis

![Payment Analysis](assets/payment_method_analysis.png)

### Monthly Revenue Query

![Monthly Revenue](assets/monthly_revenue_query.png)

---

# 📁 Project Structure

```text
Project_3_SQL_Analysis/
│
├── assets/
│   ├── database_preview.png
│   ├── revenue_by_product.png
│   ├── payment_method_analysis.png
│   └── monthly_revenue_query.png
│
├── data/
│   ├── Dataset for Data Analytics.xlsx
│   └── cleaned_ecommerce_data.csv
│
├── notebook/
│   └── sql_data_analysis.ipynb
│
├── sql_queries/
│   └── business_queries.sql
│
├── ecommerce.db
├── README.md
└── requirements.txt
```

---

# ✅ Conclusion

This project demonstrates the practical use of SQL for business intelligence and transactional data analysis.

The analysis successfully transformed structured e-commerce data into actionable insights through:

* filtering,
* aggregation,
* grouped analysis,
* KPI extraction,
* and trend evaluation.

The project highlights how SQL can be used to support analytical decision-making and business reporting workflows.

---

# 👤 Author

**Vara Prasad K**
Aspiring Data Analyst | Python · SQL · Pandas · Tableau

* GitHub: https://github.com/prasadk1628
* LinkedIn: https://www.linkedin.com/in/vara-prasad-k-4a6026230/
