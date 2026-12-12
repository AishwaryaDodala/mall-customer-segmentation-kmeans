# <img src="https://img.icons8.com/fluency/48/combo-chart.png" width="32" height="32" align="absmiddle" alt="Chart Icon" /> Mall Customer Segmentation Using K-Means Clustering

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-K--Means-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge)

---

## <img src="https://img.icons8.com/fluency/48/goal.png" width="28" height="28" align="absmiddle" alt="Project Definition Icon" /> Project Definition

Retailers and shopping malls often treat shoppers as a single uniform group, leading to generic promotions that underperform across distinct buying behaviors. This project segments mall shoppers into actionable customer groups using **unsupervised machine learning (K-Means clustering)** so marketing and merchandising teams can tailor campaigns, loyalty rewards, and store layouts to each segment.

---

## <img src="https://img.icons8.com/fluency/48/database.png" width="28" height="28" align="absmiddle" alt="Dataset Overview Icon" /> Dataset Overview

The analysis uses **`Mall_Customers.csv`**, containing demographic and spending attributes for mall visitors:

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `CustomerID` | Integer | Unique identifier assigned to each customer |
| `Gender` | Categorical | Customer gender (`Male` / `Female`) |
| `Age` | Integer | Customer age in years |
| `Annual Income (k$)` | Integer | Estimated annual income in thousands of dollars |
| `Spending Score (1-100)` | Integer | Score assigned by the mall based on spending behavior and purchasing patterns |

> **Note:** Update this table with the exact row/column count and missing-value check results from your dataset inspection step (e.g., `df.shape` and `df.isnull().sum()`).

---

## <img src="https://img.icons8.com/fluency/48/workflow.png" width="28" height="28" align="absmiddle" alt="Methodology Icon" /> Methodology

1. **Data Loading & Initial Audit:** Imported `Mall_Customers.csv`, inspected data types, checked for missing or duplicate records, and reviewed summary statistics.
2. **Exploratory Data Analysis (EDA):** Visualized distributions and relationships across `Age`, `Annual Income (k$)`, and `Spending Score (1-100)` to spot skew, outliers, and natural groupings.
3. **Feature Selection & Preprocessing:** Selected relevant numerical features for clustering and applied feature scaling (`StandardScaler`) so variables with different scales contribute evenly to distance calculations.
4. **Optimal Cluster Selection (Elbow Method):** Ran K-Means across a range of cluster counts (`k = 1` to `10`), computed Within-Cluster Sum of Squares (WCSS / inertia), and identified **`k = 5`** as the inflection ("elbow") point.
5. **Model Training & Cluster Profiling:** Fitted the final K-Means model with **5 clusters**, assigned cluster labels back to the dataset, and summarized each group's mean profile to interpret business personas.

![Elbow Curve Placeholder](assets/elbow_method.png)

---

## <img src="https://img.icons8.com/fluency/48/code.png" width="28" height="28" align="absmiddle" alt="Technology Used Icon" /> Technology Used

* **Programming Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-learn (`KMeans`, `StandardScaler`)
* **Development & Version Control:** Jupyter Notebook / VS Code, Git & GitHub

---

## <img src="https://img.icons8.com/fluency/48/idea.png" width="28" height="28" align="absmiddle" alt="Key Insights Icon" /> Key Insights

Grouping customers into **5 clusters** reveals clear behavioral differences that can guide targeted retail strategies *(replace the bracketed figures below with your exact cluster means)*:

* **High-Value / High-Spenders:** High income and high spending score — prime targets for VIP loyalty perks, early access, and premium brand promotions.
* **Careful High-Earners:** High income with lower spending score — strong potential for conversion through personalized recommendations, bundle offers, or targeted incentives.
* **Everyday / Balanced Shoppers:** Moderate income and moderate spending score — core steady traffic well-suited for seasonal sales and general retention campaigns.
* **Impulsive / Younger Spenders:** Lower-to-moderate income with high spending score — responsive to flash deals, trend-driven items, and value promotions.
* **Budget / Conservative Shoppers:** Lower income and lower spending score — best reached with discount offers, value packs, and cost-conscious messaging.

![Cluster Segments Placeholder](assets/clusters_scatter.png)

---

## <img src="https://img.icons8.com/fluency/48/checked-2.png" width="28" height="28" align="absmiddle" alt="Conclusion Icon" /> Conclusion

K-Means clustering with **5 clusters** provides a clear, interpretable segmentation of mall customers based on age, income, and spending behavior. Rather than running one-size-fits-all promotions, stakeholders can align marketing budgets and customer engagement strategies with each segment's purchasing habits. Future iterations can incorporate additional behavioral features (such as visit frequency, basket size, or channel preference) and compare clustering metrics like silhouette scores.

---

## <img src="https://img.icons8.com/fluency/48/folder-invoices.png" width="28" height="28" align="absmiddle" alt="Repository Structure Icon" /> Repository Structure

```text
mall-customer-segmentation-kmeans/
├── data/
│   └── Mall_Customers.csv
├── notebooks/
│   └── mall_customer_segmentation.ipynb
├── assets/
│   ├── elbow_method.png
│   └── clusters_scatter.png
└── README.md
