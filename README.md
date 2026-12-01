# Ecommerce-Project-On-Python-and-MySQL

# 🛒 E-Commerce Sales & Customer Analytics (Python + MySQL)

An end-to-end data analysis project exploring the **Olist Brazilian E-Commerce dataset** using **MySQL** for complex querying and **Python (Pandas, Matplotlib, Seaborn, NumPy)** for ETL automation, statistical correlation, and data visualization.

---

## 📌 Project Overview
This project automates the ingestion of multiple raw CSV datasets into a relational MySQL database (`pythonprojectB5`) and answers key business questions around sales performance, customer retention, installment behavior, seller rankings, and year-over-year revenue growth.

---

## 🛠️ Tech Stack
* **Database:** MySQL (`mysql-connector-python`)
* **Programming Language:** Python 3
* **Data Manipulation & Math:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook / Anaconda

---

## 📂 Dataset Schema
The pipeline ingests 7 relational tables from CSV files into MySQL:
1. `customers` – Customer IDs, unique IDs, zip codes, cities, and states.
2. `orders` – Order status, purchase timestamps, approval, and delivery dates.
3. `order_items` – Product IDs, seller IDs, item prices, and freight values.
4. `products` – Product categories and physical attributes.
5. `payments` – Payment types, installment counts, and transaction values.
6. `seller` – Seller IDs, cities, and states.
7. `geolocation` – Zip code prefixes, latitudes, and longitudes.

---

## 🔍 Key Business Questions & Insights

### 1. Customer & Order Volume
* **Geographic Reach:** Mapped all unique customer cities and state-wise customer distribution (with **São Paulo (SP)** leading overall customer volume).
* **2017 Order Volume:** Calculated total orders placed throughout 2017 using KPI summary cards.
* **2018 Monthly Order Trend:** Analyzed month-over-month order volume in 2018, identifying steady demand between January and August (~6,100–7,200 orders/month).

### 2. Revenue & Category Performance
* **Top Product Categories:** Ranked all 73 product categories by total revenue. Top performers include:
  1. **Health & Beauty** (`1,258,681.34 BRL`)
  2. **Watches & Gifts** (`1,205,005.68 BRL`)
  3. **Bed, Table & Bath** (`1,036,988.68 BRL`)
  4. **Sports & Leisure** (`988,048.97 BRL`)
  5. **Computer Accessories** (`911,954.32 BRL`)
* **Revenue Share:** Computed each category's exact percentage contribution to total platform revenue using SQL Window Functions (`SUM() OVER()`).

### 3. Payment & Pricing Behavior
* **Installment Adoption:** **51.46%** of all orders were paid using multi-month installments (`payment_installments > 1`).
* **Price vs. Demand Correlation:** Calculated the Pearson correlation coefficient between product price and purchase frequency (`r = -0.032`), proving virtually zero linear correlation—higher-priced items sell just as consistently as lower-priced ones.

### 4. Advanced SQL Window Function Analysis
* **Seller Leaderboard:** Ranked sellers by total revenue using `DENSE_RANK()`, identifying top-performing merchants across São Paulo and Bahia.
* **Customer Moving Average:** Computed the running moving average of order values per customer (`ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`).
* **Cumulative Yearly Sales:** Tracked cumulative monthly revenue trajectories across 2016, 2017, and 2018.
* **Year-over-Year (YoY) Growth:** Measured annual revenue growth using `LAG()`, capturing a **19.99% YoY revenue increase** in 2018 over 2017.
* **Customer Retention Rate:** Evaluated repeat purchase behavior across unique customers (`customer_unique_id`).

---

## ⚙️ How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/ecommerce-sql-python-analysis.git](https://github.com/your-username/ecommerce-sql-python-analysis.git)
   cd ecommerce-sql-python-analysis

   ## 📊 Dataset Source
This project uses the **Olist Brazilian E-Commerce Dataset**, which includes customer, order, payment, product, seller, and geolocation data.

* **Dataset Link:** http://localhost:8888/notebooks/project.ipynb
