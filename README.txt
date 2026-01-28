# Maven-Market-Power-BI-Project

📌 **Project Overview**
This project focuses on analyzing sales, customer behavior, and store performance for Maven Market, a retail chain, using Power BI.
The goal is to transform raw transactional data into interactive dashboards that provide meaningful business insights and support data-driven decision-making.
The project uses a star schema data model, custom DAX measures, and well-structured visuals to present insights clearly.

-----

🗂️**Dataset**
The analysis is based on the Maven Market dataset, consisting of multiple CSV files covering:
Customers dataset
Products dataset
Stores dataset
Regions dataset
Transactions file (transaction 1997 and transacton 1998)
Returns 1997-1998 dataset
Calendar (Date table)

-----

🎯 Objectives
1.Analyze overall sales, profit, and quantity trends over time
2.Identify top-performing and underperforming stores, products, and regions
3.Understand customer segmentation based on income, education, membership type, and purchasing behavior
4.Evaluate the impact of member cards on revenue and customer loyalty
5.Track return rates, profit margins, and other critical KPIs to assess business health
6.Identify seasonal trends and patterns to support demand forecasting

-----

⚙️ Steps Performed in Power BI
1️⃣ Data Import
*Imported all Maven Market CSV files into Power BI Desktop.

2️⃣ Data Cleaning (Power Query)
*Removed duplicates and handled missing values
*Standardized column names and data types
*Corrected date formats
*Cleaned product and category labels
*Applied transformations like merge, append, and formatting

3️⃣ Data Modeling
*Built a star schema model
*Fact Tables: Transactions, Returns
*Dimension Tables: Customers, Products, Stores, Regions, Calendar

4️⃣ DAX Measures
Created key measures including:
Average Order Value (AOV)
Avg spent per customer
Quantity Returned
Total Revenue
Total Profit
Total Quantity
Total Orders
Total Quantity Sold
Return Rate %
Profit Margin
Repeat Customer Rate
Repeat Customers
Total cost
Total Customer spend
Previous Month Returns & Orders & Revenue

-----

📊 Dashboard Pages & Visuals
🔹 Sales Performance
*Total Revenue, Quantity, and Returns KPIs
*Monthly & quarterly sales trends
*Top product brands
*Revenue by store city and store type

🔹 Customer Analysis
*Customer count and repeat rate
*Sales by income group, education, and occupation
*Member card performance (Bronze, Silver, Gold, Normal)
*Top customers by revenue

🔹 Store Performance
*Revenue and profit trends over time
*Regional sales comparison (USA, Canada, Mexico)
*Store-wise and city-wise performance
*Return rate and profit margin analysis

🔹 Filters & Interactivity
*Region
*Store Type
*Month
*Gender
*Customer Segment

-----

🔍 Key Insights
*Salem generated the highest revenue among all store cities
*Customers earning $30K–$50K contributed the largest share of sales
*Bronze Member Card holders generated over 55% of total revenue
*Tell Tale and Hermanos emerged as top-performing brands
*Q4 showed noticeable sales growth, indicating seasonal demand
*Return rate remained close to 1%, supporting healthy profit margins
*Customers with Bachelor’s and Graduate degrees contributed nearly 60% of revenue

-----

🛠️ Tools & Technologies Used
Power BI Desktop
Power Query (ETL)
DAX (Data Analysis Expressions)
Data Modeling (Star Schema)
Maven Analytics CSV Dataset

-----

If you found this project helpful, feel free to give it a star on GitHub!**
