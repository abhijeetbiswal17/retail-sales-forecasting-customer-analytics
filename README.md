# Retail Sales Forecasting & Customer Analytics

### Python | Pandas | Scikit-learn | Power BI | DAX

## Project Overview

This end-to-end data analytics project explores retail transaction data to understand sales trends, identify customer segments, and evaluate future sales predictions.

The project combines Python-based data preparation and machine learning with three interactive Power BI dashboards.

## Project Objectives

- Analyze sales revenue, orders, products, and geographic performance.
- Segment customers using Recency, Frequency, and Monetary (RFM) analysis.
- Apply K-Means clustering to identify groups with different purchasing behavior.
- Develop and evaluate a Random Forest model for daily sales forecasting.
- Present findings through interactive Power BI dashboards.

## Dataset

- Source: UCI Online Retail II dataset
- Initial records analyzed: 525,461
- Segmented customers: 4,312
- Dataset period: December 2009 to December 2010

## Tools and Technologies

- **Python:** Data cleaning and analysis
- **Pandas and NumPy:** Data manipulation
- **Scikit-learn:** K-Means clustering and Random Forest regression
- **Matplotlib:** Exploratory visualizations
- **Power BI:** Interactive dashboards
- **DAX:** Measures and dashboard calculations
- **Jupyter Notebook / VS Code:** Development environment

## Power BI Dashboards

### 1. Retail Sales Performance Dashboard

Shows revenue, orders, customers, average order value, monthly revenue trends, top products, geographic performance, and interactive date filtering.

### 2. Customer Segmentation Dashboard

Displays RFM customer segments, segment revenue, K-Means customer distribution, and an interactive comparison of customer Recency, Frequency, and Monetary values.

### 3. Sales Forecasting Dashboard

Compares actual and predicted daily sales and displays model performance metrics and forecast errors.

## Key Results

| Metric | Result |
|---|---:|
| Customer records segmented | 4,312 |
| Champion customers | 895 |
| K-Means clusters | 2 |
| Random Forest MAE | £13,100.53 |
| Random Forest RMSE | £19,974.92 |
| Random Forest R² | 0.406 |
| Previous-day baseline MAE | £26,212.23 |

The Random Forest model reduced MAE by approximately 50% compared with the previous-day baseline on the evaluated test period. However, the model still struggles with some high-revenue peaks.

## Business Insights

- Champions contribute a substantial proportion of customer revenue.
- Regular Customers represent the largest RFM customer group.
- Customer segmentation can support retention, reactivation, and targeted marketing.
- Forecasting helps identify revenue patterns, although prediction uncertainty remains important.

## Limitations

- The analysis uses historical retail data rather than live business transactions.
- Customer segmentation reflects the dataset and analysis period.
- Forecasting performance should not be assumed to generalize to future commercial conditions.

## Author

Data Analytics and Machine Learning Portfolio Project


## Dashboard Screenshots

### 1. Retail Sales Performance Dashboard
![Sales Overview](screenshots/sales_overview.png)

### 2. Customer Segmentation Dashboard
![Customer Segmentation](screenshots/customer_segmentation.png)

### 3. Sales Forecasting Dashboard
![Sales Forecasting](screenshots/sales_forecasting.png)


## Additional Documentation

For detailed methodology, analysis steps, and results, see:

[Project Documentation](docs/PROJECT_DOCUMENTATION.md)
