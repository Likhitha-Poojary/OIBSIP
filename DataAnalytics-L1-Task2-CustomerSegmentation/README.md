# Customer Segmentation Analysis using RFM and K-Means Clustering

## Project Overview

This project focuses on analyzing customer purchasing behavior and segmenting customers into different groups based on their buying patterns.

RFM (Recency, Frequency, Monetary) analysis is used to understand customer value, and K-Means Clustering is applied to group customers with similar purchasing behaviors.

The objective of this project is to help businesses identify valuable customers, improve customer retention, and create targeted marketing strategies.

---

## Dataset Description

### Online Retail Dataset

The dataset contains transaction-level information from an e-commerce company.

### Features:

- **InvoiceNo** - Unique transaction number
- **StockCode** - Product identification code
- **Description** - Product details
- **Quantity** - Number of products purchased
- **InvoiceDate** - Date and time of transaction
- **UnitPrice** - Price per product
- **CustomerID** - Unique customer identifier
- **Country** - Customer location

---

## Data Preprocessing

The following data cleaning steps were performed:

- Removed missing customer records
- Removed invalid transactions
- Handled duplicate records
- Converted data types where required
- Created a new feature called TotalAmount
- Removed negative monetary values caused by returned products

### Final Dataset:

- Total Transactions Analyzed: **401,604**
- Total Customers Segmented: **4,330**

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# Project Workflow

## 1. Exploratory Data Analysis

Performed initial analysis including:

- Dataset structure inspection
- Missing value analysis
- Data cleaning
- Transaction analysis

---

# 2. RFM Feature Engineering

RFM analysis was performed to understand customer purchasing behavior.

## Recency

Measures the number of days since the customer's last purchase.

- Lower Recency indicates recent customer activity.

## Frequency

Measures the total number of transactions made by each customer.

- Higher Frequency represents loyal customers.

## Monetary

Measures the total amount spent by each customer.

- Higher Monetary value indicates valuable customers.

---

# 3. Feature Scaling

Since K-Means clustering is based on distance calculations, StandardScaler was applied to normalize the RFM features.

This ensures that all features contribute equally during clustering.

---

# 4. Finding Optimal Number of Clusters

The Elbow Method was used to determine the best number of clusters.

The optimal number of clusters identified was:

```
K = 4
```

---

# 5. Customer Segmentation using K-Means

K-Means clustering divided customers into four different segments.

## Cluster 0 - Regular Customers

### Characteristics:
- Moderate purchase frequency
- Average spending behavior
- Regular buyers

### Marketing Strategy:
- Provide personalized recommendations
- Encourage repeat purchases
- Introduce loyalty rewards

---

## Cluster 1 - At-Risk Customers

### Characteristics:
- Customers with high inactivity period
- Low purchase frequency
- Low spending behavior

### Marketing Strategy:
- Send reactivation campaigns
- Provide special discounts
- Encourage customers to return

---

## Cluster 2 - VIP / Champion Customers

### Characteristics:
- Most recent purchases
- Very high transaction frequency
- Highest spending customers

### Marketing Strategy:
- Provide exclusive offers
- Create loyalty programs
- Give premium customer benefits

---

## Cluster 3 - Loyal High-Value Customers

### Characteristics:
- Recent purchases
- High transaction frequency
- High customer value

### Marketing Strategy:
- Maintain engagement
- Provide appreciation rewards
- Encourage referrals

---

# Visualizations Created

The project contains the following visualizations:

- Recency Distribution
- Frequency Distribution
- Monetary Distribution
- Elbow Method Curve
- Customer Cluster Visualization
- Cluster Profile Analysis
- Customer Count per Cluster

---

# Business Insights and Recommendations

Based on customer segmentation:

1. VIP customers should receive priority services because they contribute significantly to revenue.

2. At-risk customers should be targeted with personalized offers and retention campaigns.

3. Regular customers can be converted into loyal customers through engagement strategies.

4. Businesses can improve marketing efficiency by targeting customers based on purchasing behavior.

---

# Project Structure

```
DataAnalytics-L1-Task2-CustomerSegmentation

│
├── Customer_Segmentation.ipynb
│
├── README.md
│
├── customer_segmentation_dataset.csv
│
└── output
    │
    ├── recency_distribution.png
    ├── frequency_distribution.png
    ├── monetary_distribution.png
    ├── elbow_method.png
    ├── cluster_recency_frequency.png
    ├── cluster_frequency_monetary.png
    ├── cluster_profile.png
    ├── cluster_customer_count.png
    └── customer_segments.csv
```

---

# Conclusion

This project demonstrates how machine learning techniques can be used to analyze customer behavior and create meaningful customer segments.

By combining RFM analysis with K-Means clustering, businesses can identify valuable customers, improve retention strategies, personalize marketing campaigns, and make data-driven decisions.
