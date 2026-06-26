# E-Commerce Sales Analytics Dashboard

## Project Overview
This project is an interactive **E-Commerce Sales Analytics Dashboard** created using **Power BI**. The dashboard helps analyze total revenue, total orders, total customers, quantity sold, country-wise revenue, product performance, price range sales, and monthly order trends.

## Dashboard Preview
![Dashboard Preview](dashboard.png)

google document : https://docs.google.com/document/d/18_cQZEruQX_57pKgyAQwqK1gmHlvMDQqnHRo1PKzttw/edit?usp=sharing

## Objective
The main objective of this project is to understand e-commerce sales performance and convert raw sales data into useful business insights.

## Key KPIs
- Total Revenue
- Total Orders
- Total Customers
- Total Quantity Sold
- Customer Sales Contribution
- Top Products by Revenue
- Revenue by Country
- Sales by Price Range
- Monthly Orders

## Tools Used
- Microsoft Excel
- SQL / MySQL
- Power BI
- Power Query
- DAX

## Data Cleaning
The dataset was cleaned before creating the dashboard.

Main cleaning steps:
- Removed null values
- Fixed data types
- Created total sales column
- Sorted date column
- Checked duplicate records
- Formatted price and quantity columns
- Prepared clean data for Power BI

## DAX Measures Used

```DAX
Total Sales = SUM(clean_data[totalsales])

Total Orders = DISTINCTCOUNT(clean_data[InvoiceNo])

Total Customers = DISTINCTCOUNT(clean_data[CustomerID])

Total Quantity = SUM(clean_data[Quantity])
