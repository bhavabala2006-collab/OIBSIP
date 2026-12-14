# Customer Segmentation Using Python

## Project Overview
Customer Segmentation is a Data Analytics and Machine Learning project that groups customers based on their annual income and spending behaviour using the K-Means Clustering algorithm.

The project helps businesses understand different customer groups and develop targeted marketing strategies.

## Objectives
- Analyse customer demographic information.
- Explore annual income and spending patterns.
- Perform Exploratory Data Analysis (EDA).
- Apply K-Means Clustering.
- Identify five distinct customer segments.
- Generate meaningful business insights.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset
**Dataset:** Mall Customers Dataset

- Total records: 200
- Total columns: 5
- Features: CustomerID, Gender, Age, Annual Income and Spending Score.

## Project Workflow
1. Data Loading
2. Data Inspection
3. Data Quality Analysis
4. Exploratory Data Analysis
5. Data Visualization
6. Feature Selection
7. Data Standardization
8. Elbow Method
9. K-Means Clustering
10. Customer Segment Analysis

## Machine Learning Algorithm
**K-Means Clustering**

The Elbow Method was used to select five clusters. Customers were grouped using Annual Income and Spending Score.

## Customer Segments

| Cluster | Customers | Segment |
|---|---:|---|
| 0 | 81 | Average Income – Average Spending |
| 1 | 39 | High Income – High Spending |
| 2 | 22 | Low Income – High Spending |
| 3 | 35 | High Income – Low Spending |
| 4 | 23 | Low Income – Low Spending |

## Key Findings
- The largest segment contains 81 customers.
- High-income, high-spending customers form an important target group.
- Low-income, high-spending customers show strong spending behaviour.
- High-income, low-spending customers may respond to targeted promotions.

## Expected Project Structure
```text
Customer-Segmentation-Using-Python/
│
├── data/
│   └── Mall_Customers.csv
│
├── notebooks/
│   └── customer_segmentation.ipynb
│
├── outputs/
│   ├── charts/
│   ├── customer_segments.csv
│   └── cluster_summary.csv
│
├── models/
│
├── README.md
├── Final_Report.md
├── requirements.txt
└── .gitignore
```

## Conclusion
This project demonstrates how customer data can be analysed using Python and K-Means Clustering. The identified customer segments provide useful insights into customer behaviour and can support data-driven marketing decisions.

---
**Project Category:** Data Analytics / Customer Segmentation  
**Algorithm:** K-Means Clustering  
**Environment:** Jupyter Notebook
