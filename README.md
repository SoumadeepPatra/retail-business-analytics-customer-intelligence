# 🛍️ Online Retail Analytics
### Turning E-Commerce Transaction Data into Actionable Business Insights

<p align="center">
  <strong>End-to-End Data Analytics Project | Python | Pandas | SQL Concepts | Business Intelligence</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas" />
  <img src="https://img.shields.io/badge/NumPy-Computing-013243?logo=numpy" />
  <img src="https://img.shields.io/badge/Matplotlib-Visualization-orange" />
  <img src="https://img.shields.io/badge/Seaborn-Visualization-4C72B0" />
  <img src="https://img.shields.io/badge/Jupyter-Notebooks-orange?logo=jupyter" />
</p>

---

## 📌 Project Overview

How can an online retail business understand its customers, increase revenue, identify its best-performing products, and improve customer retention?

This project explores real-world retail transaction data to answer these questions through an end-to-end data analytics workflow.

Using Python and statistical analysis, I investigated sales performance, customer purchasing behaviour, product performance, customer segmentation, market basket patterns, sales trends, and customer retention.

The goal was not just to analyse data, but to translate analytical findings into practical business recommendations that can support better decision-making.

## 🎯 Business Objectives

- Understand overall sales and revenue performance.
- Identify top-performing products and product categories.
- Analyse customer purchasing behaviour and spending patterns.
- Segment customers using RFM (Recency, Frequency, Monetary) analysis.
- Discover products frequently purchased together.
- Examine historical sales trends and demonstrate a baseline forecasting approach.
- Measure customer retention using cohort analysis.
- Develop actionable recommendations to improve business performance.

## 🗂️ Project Workflow

The project is organised into eight analytical modules, followed by a final business insights and reporting stage.

| Module | Analysis | Key Activities |
|---|---|---|
| 01 | Project Introduction | Business understanding, objectives and scope |
| 02 | Data Understanding | Dataset structure, data types and initial exploration |
| 03 | Data Cleaning | Missing values, duplicates, cancellations and preprocessing |
| 04 | Exploratory Data Analysis | Sales KPIs, revenue trends and customer/product analysis |
| 05 | RFM Analysis | Customer scoring and customer segmentation |
| 06 | Product & Market Basket Analysis | Product performance, Pareto analysis and association rules |
| 07 | Sales Forecasting | Monthly sales trends and moving-average baseline |
| 08 | Cohort Analysis | Customer retention, repeat purchases and purchase frequency |
| 09 | Final Business Insights | Business recommendations, reporting and GitHub documentation |

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data analysis and analytical programming |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analysis and documentation |
| Mlxtend | Frequent itemsets and association rule mining |
| Git & GitHub | Version control and project presentation |

## 📊 Key Analytical Areas

### 1. Data Cleaning & Preprocessing
- Identified missing values and duplicate transactions.
- Converted transaction dates into appropriate datetime format.
- Investigated cancelled invoices and returned quantities.
- Examined zero-price and unusual high-quantity transactions.
- Created revenue and date-based analytical features.
- Prepared a cleaned dataset for downstream analysis.

### 2. Exploratory Data Analysis (EDA)
- Analysed total revenue, orders, customers and products.
- Examined monthly sales performance.
- Identified top-performing products.
- Compared revenue across countries.
- Analysed customer purchasing behaviour.
- Investigated sales patterns by weekday and hour.

### 3. RFM Customer Segmentation

Applied RFM analysis to understand customer value and purchasing behaviour.

- **Recency:** How recently did a customer purchase?
- **Frequency:** How often did the customer purchase?
- **Monetary:** How much revenue did the customer generate?

Customers were grouped into actionable segments, including:

- Champions
- Loyal Customers
- Cannot Lose Them
- At Risk
- Potential Loyalists
- New Customers
- Hibernating
- Others

**Business objective:** Identify valuable customers, recognise customers at risk of becoming inactive, and develop targeted retention strategies.

### 4. Product Performance & Market Basket Analysis

Product analysis focused on:
- Revenue contribution by product.
- Quantity sold and order frequency.
- Top-performing products.
- Pareto analysis to understand revenue concentration.

Market Basket Analysis explored product associations using:
- Support
- Confidence
- Lift
- Apriori algorithm
- Association rules

**Business objective:** Identify product combinations that could support cross-selling, product bundling and promotional strategies.

### 5. Sales Forecasting

Explored historical monthly revenue patterns and implemented a moving-average baseline forecasting approach.

The analysis also introduced:
- Naive forecasting.
- Moving-average forecasting.
- MAE (Mean Absolute Error).
- MSE (Mean Squared Error).
- RMSE (Root Mean Squared Error).

**Important limitation:** The available complete monthly history in the forecasting analysis was limited. Therefore, the moving-average forecast is treated as a baseline demonstration, not a production-ready forecasting model.

### 6. Cohort & Customer Retention Analysis

Analysed customer behaviour over time using cohort analysis.

Key activities:
- Identified each customer's first purchase month.
- Grouped customers into acquisition cohorts.
- Calculated monthly customer retention.
- Created a cohort retention matrix and heatmap.
- Analysed repeat purchase behaviour.
- Examined customer purchase frequency.

**Business objective:** Understand how customer retention changes over time and identify opportunities to improve repeat purchases.

## 💡 Key Business Insights

The following are selected findings from the current analytical work. Final figures should be interpreted alongside the dataset coverage and filtering rules used in each notebook.

| Finding | Analytical Insight |
|---|---|
| Customer concentration | RFM analysis identified a Champions segment contributing approximately 66.18% of the analysed customer revenue. |
| Customer retention | Cohort analysis revealed differences in retention patterns across customer acquisition months. |
| Repeat purchasing | Approximately 59.52% of identifiable customers in the repeat-purchase analysis were repeat customers. |
| Purchase frequency | Average purchase frequency was approximately 3.55 orders per customer, with a median of 2. |
| Product concentration | Pareto analysis indicated that a relatively small proportion of products generated approximately 80% of product revenue in the analysed dataset. |
| Forecasting limitations | A short history of complete monthly observations limits the reliability of long-term sales forecasts. |

## 📈 Business Recommendations

Based on the analytical methods and findings, the following strategies can be considered:

**Customer Retention**
- Introduce loyalty rewards for high-value customers.
- Develop targeted win-back campaigns for inactive customers.
- Encourage first-time buyers to make a second purchase.

**Revenue Growth**
- Prioritise products with strong revenue contribution.
- Investigate products with high sales volume but comparatively low revenue.
- Use product associations to create relevant bundles and cross-selling campaigns.

**Marketing Strategy**
- Personalise campaigns according to customer segments.
- Allocate retention budgets based on customer value and inactivity.
- Monitor cohort retention to evaluate customer acquisition quality.

**Business Planning**
- Track monthly revenue and order trends.
- Improve forecasting reliability with more complete historical data.
- Monitor KPIs regularly to support operational decisions.
