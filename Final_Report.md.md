**FINAL PROJECT REPORT**

&#x20;**Customer Segmentation Using Python**



\## 1. Introduction



Customer Segmentation is a data-driven approach used to divide customers into different groups based on their characteristics and purchasing behaviour.



This project applies Python and Machine Learning techniques to analyse customer data and identify meaningful customer segments using K-Means Clustering.



\## 2. Problem Statement



Businesses often find it difficult to understand different customer behaviours. Treating all customers equally may result in ineffective marketing strategies.



This project aims to identify customer groups based on annual income and spending scores to support better business decisions.



\## 3. Objectives



\- Analyse customer demographic data.

\- Understand customer income and spending patterns.

\- Identify customer groups using clustering.

\- Visualize customer segments.

\- Generate actionable business insights.



\## 4. Tools and Technologies



| Technology | Purpose |

|---|---|

| Python | Programming |

| Pandas | Data manipulation |

| NumPy | Numerical operations |

| Matplotlib | Data visualization |

| Seaborn | Statistical visualization |

| Scikit-learn | Machine Learning |

| Jupyter Notebook | Development environment |



\## 5. Dataset Description



The Mall Customers dataset contains 200 customer records and five columns.



| Column | Description |

|---|---|

| CustomerID | Unique customer identifier |

| Gender | Customer gender |

| Age | Customer age |

| Annual Income (k$) | Annual income in thousands |

| Spending Score (1-100) | Customer spending score |



\## 6. Data Quality Analysis



The dataset was inspected using Pandas.



\- Total records: 200

\- Total columns: 5

\- Missing values: 0

\- Duplicate records: 0



The dataset contained no missing values or duplicate rows.



\## 7. Exploratory Data Analysis



Exploratory Data Analysis was performed to understand customer characteristics and patterns.



The following visualizations were created:



1\. Customer Gender Distribution

2\. Customer Age Distribution

3\. Annual Income Distribution

4\. Spending Score Distribution

5\. Annual Income vs Spending Score

6\. Correlation Heatmap



These visualizations helped identify patterns in customer demographics, income and spending behaviour.



\## 8. Data Preprocessing



Two important features were selected:



\- Annual Income (k$)

\- Spending Score (1-100)



StandardScaler from Scikit-learn was used to standardize the selected features before applying K-Means Clustering.



\## 9. Elbow Method



The Elbow Method was used to determine the appropriate number of clusters.



The Within-Cluster Sum of Squares (WCSS) was calculated for different cluster counts.



Based on the resulting graph, five clusters were selected for customer segmentation.



\## 10. K-Means Clustering



The K-Means algorithm was implemented with the following configuration:



\- Number of clusters: 5

\- Random state: 42

\- Initialization: 10 runs



The algorithm grouped customers based on annual income and spending scores.



\## 11. Results and Analysis



The clustering algorithm identified five customer segments.



| Cluster | Average Age | Average Income | Average Spending | Customers |

|---|---:|---:|---:|---:|

| 0 | 42.72 | 55.30 | 49.52 | 81 |

| 1 | 32.69 | 86.54 | 82.13 | 39 |

| 2 | 25.27 | 25.73 | 79.36 | 22 |

| 3 | 41.11 | 88.20 | 17.11 | 35 |

| 4 | 45.22 | 26.30 | 20.91 | 23 |



\### Customer Segment Interpretation



\*\*Cluster 0 – Average Income, Average Spending\*\*



This is the largest customer group, containing 81 customers. They demonstrate moderate income and spending behaviour.



\*\*Cluster 1 – High Income, High Spending\*\*



This group contains 39 customers. They have high annual incomes and high spending scores, making them a valuable target for loyalty programs.



\*\*Cluster 2 – Low Income, High Spending\*\*



This group contains 22 customers. Despite having lower average incomes, they demonstrate high spending scores.



\*\*Cluster 3 – High Income, Low Spending\*\*



This group contains 35 customers. They have high annual incomes but relatively low spending scores. Targeted marketing may help improve engagement.



\*\*Cluster 4 – Low Income, Low Spending\*\*



This group contains 23 customers. They have lower annual incomes and lower spending scores.



\## 12. Business Insights



\- The largest customer segment contains 81 customers.

\- High-income and high-spending customers represent an important marketing opportunity.

\- Customers with lower incomes but higher spending scores show interesting purchasing behaviour.

\- High-income customers with lower spending scores could be targeted with personalized promotional campaigns.

\- Customer segmentation can help businesses improve marketing decisions.



\## 13. Conclusion



The Customer Segmentation project successfully applied Exploratory Data Analysis and K-Means Clustering to identify five different customer groups.



The analysis demonstrates how Python-based data analytics and machine learning techniques can help businesses understand customer behaviour and make informed marketing decisions.



\## 14. Future Enhancements



\- Build an interactive customer segmentation dashboard.

\- Analyse larger customer datasets.

\- Experiment with additional clustering algorithms.

\- Develop more detailed customer behaviour analysis.

\- Integrate real-time customer data.



\---

\*\*Project Title:\*\* Customer Segmentation Using Python  

\*\*Domain:\*\* Data Analytics  

\*\*Algorithm:\*\* K-Means Clustering  

\*\*Status:\*\* Analysis and clustering completed



