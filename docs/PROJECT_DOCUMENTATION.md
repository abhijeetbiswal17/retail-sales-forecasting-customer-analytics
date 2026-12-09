# Project Documentation

## Project Title
Retail Sales Forecasting & Customer Analytics

## 1. Problem Statement

Retail businesses need to understand sales trends, customer behavior, and future sales patterns in order to make better business decisions.

This project was developed to:
- analyze historical retail transactions,
- segment customers based on purchasing behavior,
- identify high-value customers,
- and evaluate a machine learning model for sales forecasting.

## 2. Dataset Description

The project uses the Online Retail II dataset.

### Dataset summary
- Total records analyzed: 525,461
- Dataset period: December 2009 to December 2010
- Main fields:
  - Invoice
  - StockCode
  - Description
  - Quantity
  - InvoiceDate
  - Price
  - Customer ID
  - Country

## 3. Data Cleaning and Preparation

The dataset was cleaned in Python using Pandas.

### Cleaning steps performed
- checked dataset structure and missing values
- handled missing product descriptions
- retained missing Customer ID values only where necessary
- removed duplicate records
- created Revenue column:
  
  Revenue = Quantity × Price

- created Month Start field for monthly analysis
- aggregated daily and monthly sales for dashboard reporting

### Final observations after cleaning
- Customer ID remained missing for some rows
- Revenue column was created successfully
- cleaned data was used for Power BI dashboards and modeling

## 4. Exploratory Data Analysis

Sales analysis was performed to understand business performance.

### Main analyses
- monthly revenue trend
- top 10 products by revenue
- top countries by revenue
- total revenue
- total orders
- total customers
- average order value

## 5. Customer Segmentation

Customer segmentation was done using RFM analysis.

### RFM metrics
- **Recency**: How recently a customer purchased
- **Frequency**: How often a customer purchased
- **Monetary**: How much a customer spent

### RFM segmentation results
- Segmented customers: 4,312
- Champions: 895
- Regular Customers: 1,662
- At Risk: 273
- Low Engagement: 1,234
- New or Occasional: 248

These segments were visualized in the Customer Segmentation Dashboard.

## 6. K-Means Clustering

K-Means clustering was applied on customer-level features.

### Inputs used
- Recency
- Frequency
- Monetary

### Result
- Number of clusters: 2

### Cluster summary
- Cluster 0: 2,670 customers
- Cluster 1: 1,642 customers

An interactive cluster comparison was created in Power BI using a metric selector for:
- Average Recency
- Average Frequency
- Average Monetary

## 7. Sales Forecasting

A Random Forest regression model was built to forecast daily sales.

### Forecasting workflow
- aggregated daily sales
- created model features
- split data into train and test periods
- trained Random Forest model
- compared predictions against actual daily sales

### Model performance
- MAE: 13,100.53
- RMSE: 19,974.92
- R² Score: 0.406
- Previous-day baseline MAE: 26,212.23

### Interpretation
The Random Forest model performed better than the baseline and captured the general sales pattern, but still struggled with some major sales peaks.

## 8. Power BI Dashboard Pages

### Page 1 — Retail Sales Performance Dashboard
Includes:
- Total Revenue
- Total Orders
- Total Customers
- Average Order Value
- Monthly Revenue Trend
- Top 10 Products by Revenue
- Top 10 Countries by Revenue
- Date slicer
- Sales insights

### Page 2 — Customer Segmentation Dashboard
Includes:
- Segmented Customers KPI
- Champions KPI
- Customer Clusters KPI
- Customers by RFM Segment
- Revenue by Customer Segment
- K-Means Customer Distribution
- RFM Cluster Comparison with metric selector

### Page 3 — Sales Forecasting Dashboard
Includes:
- MAE KPI
- RMSE KPI
- R² Score KPI
- Actual vs Predicted Daily Sales
- Daily Forecast Error Analysis

## 9. Key Business Insights

- Champion customers contribute a major share of revenue.
- Regular Customers form the largest customer segment.
- Customer segmentation helps support retention and re-engagement strategies.
- Forecasting helps estimate future demand and evaluate sales volatility.
- The forecasting model can be improved further with richer features and more advanced time-series methods.

## 10. Limitations

- This project uses historical dataset data, not live company data.
- Some customer IDs were missing in the raw dataset.
- The forecasting model has moderate predictive power and misses some extreme peaks.
- Publicly shared PBIX and notebooks should be reviewed for privacy before production use.

## 11. Tools and Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook
- Power BI
- DAX
- GitHub

## 12. Conclusion

This project demonstrates an end-to-end analytics workflow combining data cleaning, exploratory analysis, customer segmentation, machine learning, and dashboard development.

It highlights practical skills in Python, Power BI, DAX, and business-focused data storytelling.
