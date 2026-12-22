# Customer Segmentation & Personalization Using Machine Learning

## 1. Project Overview

This project focuses on customer segmentation and personalization using machine learning techniques. It analyzes credit card customer behavioral data to identify different customer groups using K-Means clustering.

The project helps financial institutions understand customer spending patterns, cash advance behavior, payment activity, and credit utilization characteristics to support targeted marketing and customer engagement strategies.

## 2. Project Objectives

- Analyze customer credit card behavioral patterns.
- Perform exploratory data analysis.
- Identify customer groups using K-Means clustering.
- Determine the appropriate number of clusters using the Elbow Method.
- Visualize customer segments using PCA.
- Develop personalized customer engagement strategies.
- Generate managerial insights for banking and financial institutions.

## 3. Dataset Information

- **Dataset:** Credit Card Dataset for Clustering
- **Source:** Kaggle
- **Dataset Handle:** `arjunbhasin2013/ccdata`
- **Dataset File:** `CC GENERAL.csv`

The notebook automatically downloads the dataset from Kaggle, with a public GitHub dataset copy configured as a fallback.

### Features Used

| Feature | Description |
|---|---|
| BALANCE | Outstanding credit card balance |
| PURCHASES | Total purchase amount |
| CASH_ADVANCE | Cash advance amount |
| CREDIT_LIMIT | Customer credit card limit |
| PAYMENTS | Total payment amount |
| TENURE | Customer relationship duration |

## 4. Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- KaggleHub
- Requests

## 5. Project Workflow

1. Import Python libraries.
2. Automatically download the dataset.
3. Perform exploratory data analysis.
4. Select customer behavioral features.
5. Handle missing values using median imputation.
6. Standardize features using StandardScaler.
7. Apply the Elbow Method.
8. Train the K-Means clustering model.
9. Generate four customer clusters.
10. Visualize clusters using PCA.
11. Develop customer personalization strategies.

## 6. Machine Learning Techniques

### K-Means Clustering

An unsupervised learning algorithm used to group customers with similar behavioral characteristics.

### Elbow Method

Used to examine clustering inertia across different numbers of clusters.

### Principal Component Analysis (PCA)

Used to reduce the six-dimensional feature space into two components for visualization.

### StandardScaler

Used to standardize features so that variables with larger numerical values do not disproportionately influence clustering.

## 7. Customer Segments

The notebook assigns illustrative segment labels based on the resulting cluster profiles.

| Customer Segment | Personalization Strategy |
|---|---|
| High Spender | Assess premium cards and lifestyle benefits |
| Low Activity | Re-engagement campaigns and suitable low-cost offers |
| Cash Advance Heavy | Repayment support and debt consolidation suitability |
| Other / Potential Transactors | Cashback and reward card suitability |

Segment labels are determined from actual cluster characteristics rather than fixed cluster numbers.

## 8. Visualizations

- Elbow Method Graph
- Customers in Each Cluster
- PCA-Based Customer Segmentation Scatter Plot
- Customer Segment Summary
- Customer Segment Distribution

## 9. Business Applications

- Targeted marketing campaigns
- Customer relationship management
- Personalized banking products
- Customer engagement strategies
- Marketing budget allocation
- Customer retention planning

## 10. Project Structure

```text
Customer-Segmentation-and-Personalization/
│
├── Customer_Segmentation_and_Personalization.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## 11. Installation and Execution

### Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Customer-Segmentation-and-Personalization.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Notebook

```bash
jupyter notebook
```

Open the notebook and execute all cells in sequence.

An internet connection is required for automatic dataset downloading.

## 12. Expected Outputs

- Cleaned and standardized customer data
- Optimal cluster exploration
- Four customer clusters
- Customer segment profiles
- PCA visualization
- Personalized customer strategies
- Managerial insights

## 13. Conclusion

This project demonstrates how unsupervised machine learning can support customer segmentation and personalized banking strategies. The analysis provides a foundation for understanding customer behavior and developing relevant marketing campaigns.

## 14. Limitations

Customer segment labels are illustrative and should be validated before business deployment. Cluster membership is not a credit score, and affordability and consent should be considered before offering credit products.
