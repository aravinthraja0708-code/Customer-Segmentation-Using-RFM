# Customer Segmentation Using RFM Analysis

## Project Overview

This project focuses on customer segmentation using data science and machine learning techniques. The main objective is to group customers based on their purchasing behaviour and identify different customer segments.

RFM analysis is used to understand customer behaviour based on three important factors: Recency, Frequency, and Monetary value.

## Objectives

- Analyse customer purchasing behaviour.
- Calculate Recency, Frequency, and Monetary values.
- Clean and preprocess transaction data.
- Apply feature scaling and log transformation.
- Perform customer segmentation using K-Means clustering.
- Identify the optimal number of clusters.
- Visualize customer segments using PCA.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Methodology

### 1. Data Cleaning
Removed cancelled transactions, returns, and invalid transactions.

### 2. RFM Analysis
Calculated three customer metrics:

- Recency: Number of days since the customer's last purchase.
- Frequency: Number of unique invoices.
- Monetary: Total amount spent by the customer.

### 3. Data Preprocessing
Applied log transformation to reduce skewness and StandardScaler for feature scaling.

### 4. K-Means Clustering
Used the Elbow Method and Silhouette Score to identify the suitable number of customer clusters.

The selected number of clusters was **3**, with a Silhouette Score of approximately **0.418**.

### 5. PCA Visualization
Applied Principal Component Analysis (PCA) to reduce the data into two dimensions and visualize the customer segments.

## Results

- Identified three customer clusters.
- Compared clustering performance using Silhouette Scores.
- Visualized customer groups using a PCA scatter plot.
- Demonstrated how customer purchasing patterns can be analysed using machine learning.

## Project Structure

```text
Customer-Segmentation-Using-RFM/
│
├── rfm_starter.ipynb
├── README.md
└── dataset/
```

## How to Run

1. Download or clone this repository.
2. Open Google Colab.
3. Upload the Jupyter Notebook and required dataset.
4. Install the required Python libraries if needed.
5. Run the notebook cells sequentially.
6. Explore the RFM analysis, clustering results, and PCA visualization.

## Conclusion

This project demonstrates how RFM analysis and K-Means clustering can be used to understand customer purchasing behaviour. Customer segmentation helps businesses identify different customer groups and make better data-driven marketing decisions.

---

**Project Domain:** Data Science

**Project Type:** Customer Segmentation

**Task:** Virtual Works – Data Science Task 3