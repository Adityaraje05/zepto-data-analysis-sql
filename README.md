🛍️ Zepto Inventory Analytics using PostgreSQL

📌 Overview
This project demonstrates how SQL can be used to analyze inventory and pricing data from an e-commerce platform. Using PostgreSQL, the project covers the complete workflow from database creation and data preparation to extracting business insights from product-level information.
The dataset represents products available on Zepto and contains details such as category, price, discount, stock status, quantity, and product weight.

🎯 Objectives

* Build a relational database from raw inventory data.
* Perform exploratory analysis to understand the dataset.
* Clean and transform data for better accuracy.
* Generate insights related to pricing, discounts, and inventory.
* Practice real-world SQL queries commonly used in data analytics.

 🗂 Dataset Information

Each row corresponds to an individual product entry and contains the following attributes:

| Column                 | Description                  |
| ---------------------- | ---------------------------- |
| sku_id                 | Unique product identifier    |
| category               | Product category             |
| name                   | Product name                 |
| mrp                    | Maximum Retail Price         |
| discountPercent        | Discount percentage offered  |
| availableQuantity      | Units available in stock     |
| discountedSellingPrice | Selling price after discount |
| weightInGms            | Weight of the product        |
| outOfStock             | Stock availability status    |
| quantity               | Number of units              |


 🔎 Exploratory Data Analysis

Several SQL queries were used to:

* Count total products available.
* Identify distinct product categories.
* Detect missing values.
* Compare in-stock and out-of-stock products.
* Find duplicate product names.
* Understand overall inventory distribution.

🧹 Data Preprocessing

The following cleaning steps were performed:

* Removed invalid records containing zero prices.
* Standardized price values for analysis.
* Verified data consistency across columns.
* Prepared the dataset for business reporting.

📈 Analysis and Insights

Top Discounts

Identified products offering the highest discount percentages.

### Stock Monitoring

Found premium products that were unavailable in stock.

Category Revenue Estimation

Estimated category-wise revenue based on selling price and quantity.

Discount Trends

Ranked categories according to average discount offered.

Value for Money Analysis

Calculated price per gram to identify economical products.

Product Segmentation

Grouped products into different weight ranges for better classification.

Inventory Weight Analysis

Measured cumulative inventory weight across categories.

⚙️ Technologies Used

* PostgreSQL
* SQL
* pgAdmin
* CSV Dataset

🚀 Project Workflow

1. Create database and table structure.
2. Import inventory dataset.
3. Explore and validate the data.
4. Clean inconsistent records.
5. Perform analytical queries.
6. Extract business insights.


🎓 Skills Demonstrated

* SQL Query Writing
* Data Cleaning
* Exploratory Data Analysis
* Aggregate Functions
* CASE Statements
* GROUP BY and HAVING
* Window Functions
* Business Analytics


👨‍💻 Author

Aditya Nikrad
B.Tech Computer Science & Engineering
Java Full Stack Developer | SQL Enthusiast | Data Analytics Learner
