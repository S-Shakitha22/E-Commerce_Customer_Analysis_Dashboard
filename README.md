📊 Ecommerce Customer Analysis Dashboard


📌 Overview

This Power BI dashboard focuses on analyzing Customer Behavior and Lifetime Value using Ecommerce sales data. Itprovides a high-level overview of customer performance trends based on order history.


🎯 Objective

The goal of this dashboard page is to:

         -Track customer growth trends
         -Analyze customer lifetime value over time
         -Monitor customer acquisition patterns
         -Identify performance fluctuations by order date


📈 Key Visuals 

1️⃣ Customer Lifetime by Order Date (Line Chart)
           -Displays trend of customer lifetime value over time      
           -Helps identify seasonal patterns
           -Highlights customer growth consistency
2️⃣ Total Customers (Card Visual)
          -Shows total distinct customers
          -Provides overall customer base size
3️⃣ Total Orders (Card Visual)
          -Displays total number of orders placed
          -Helps measure customer engagement
4️⃣ Revenue Overview (Card Visual)
          -Shows total sales revenue
          -Tracks overall business performance


🛠 Tools Used

Microsoft Power BI
DAX (Data Analysis Expressions)
Data Modeling
Time Intelligence Functions


📊 DAX Measures Used 

Example measures used:

Total Customers = DISTINCTCOUNT(Ecommerce[CustomerID])
Total Orders = COUNT(Ecommerce[OrderID])
Total Revenue = SUM(Ecommerce[Sales])
Customer Lifetime Value =DIVIDE([Total Revenue], [Total Customers])


📂 Dataset

The dataset includes:
       -Customer ID
       -Order ID
       -Order Date
       -Sales Amount
       -Product Details


🚀 Insights Generated

      -Customer growth trend over time
      -Revenue consistency
      -Order frequency behavior
      -Lifetime value tracking

📌 Conclusion

It provides a foundational understanding of customer and revenue performance.
It serves as the base analysis layer before moving to advanced analytics like churn analysis and repeat customer segmentation.
