Monthly Revenue and Order Volume Analysis
🎯 Objective:

The goal of this project is to analyze monthly revenue and order volume using the Sample Superstore dataset in Google Colab with SQL queries.

Revenue → SUM(amount)

Order Volume → COUNT(DISTINCT order_id)

Time Dimension → Extracted from order_date using STRFTIME

🛠️ Tools & Libraries:

Google Colab (runtime environment)

SQLite (database engine)

ipython-sql (SQL magic in Colab)

Pandas (data preprocessing + export results)

📂 Dataset:

File: /content/Sample - Superstore.csv

Important Columns:

Order Date → renamed to order_date

Order ID → renamed to order_id

Sales → renamed to amount

🚀 Steps Implemented:
1️⃣ Load Data into SQLite
import sqlite3
import pandas as pd

# Create SQLite connection
conn = sqlite3.connect("sales.db")

# Load dataset
df = pd.read_csv("/content/Sample - Superstore.csv", encoding='latin-1')

# Rename columns for SQL use
df = df.rename(columns={
    "Order Date": "order_date",
    "Order ID": "order_id",
    "Sales": "amount"
})

# Convert dates
df["order_date"] = pd.to_datetime(df["order_date"])

# Write to SQLite
df.to_sql("orders", conn, if_exists="replace", index=False)

2️⃣ Connect Colab to SQLite
!pip install ipython-sql -q
%load_ext sql
%sql sqlite:///sales.db

3️⃣ Run SQL Query
%%sql
SELECT
    STRFTIME('%Y', order_date) AS year,
    STRFTIME('%m', order_date) AS month,
    SUM(amount) AS total_revenue,
    COUNT(DISTINCT order_id) AS order_volume
FROM orders
GROUP BY year, month
ORDER BY year, month;

4️⃣ Export Results to CSV
query = """
SELECT
    STRFTIME('%Y', order_date) AS year,
    STRFTIME('%m', order_date) AS month,
    SUM(amount) AS total_revenue,
    COUNT(DISTINCT order_id) AS order_volume
FROM orders
GROUP BY year, month
ORDER BY year, month;
"""

df_results = pd.read_sql(query, conn)
df_results.to_csv("monthly_revenue_orders.csv", index=False)
df_results.head()

📊 Sample Output:
Year	Month	Total_Revenue	Order_Volume
2019	01	32,500.50	420
2019	02	28,340.75	390
2019	03	45,210.60	510

📦 Deliverables:

monthly_revenue_orders.sql → SQL query script

monthly_revenue_orders.csv → Results table (exported from Colab)

notebook.ipynb → Full Google Colab workflow
