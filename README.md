#  Customer Segmentation Analysis using RFM & K-Means Clustering

## Overview

Customer segmentation is a crucial business strategy that helps organizations understand their customers based on purchasing behavior. This project uses **RFM (Recency, Frequency, Monetary) Analysis** and **K-Means Clustering** to classify customers into meaningful groups, enabling data-driven marketing and customer retention strategies.

The project covers the complete data analysis pipeline—from data cleaning and preprocessing to customer segmentation, visualization, and business insights.

---

## Objectives

- Clean and preprocess retail transaction data.
- Calculate RFM metrics for each customer.
- Segment customers using K-Means Clustering.
- Visualize customer clusters using PCA.
- Generate business-friendly customer segments.
- Export the final segmentation report.

---

## Project Structure

```
Customer-Segmentation-Analysis/
│
├── Customer_Segmentation_Analysis.ipynb
├── Customer_Segmentation_Report.csv
├── Online Retail.xlsx
├── requirements.txt
└── README.md
```

---

## Tech Stack

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Dataset

The project uses the **Online Retail Dataset**, which contains transactional records from an online retail store.

### Features

- InvoiceNo
- StockCode
- Description
- Quantity
- InvoiceDate
- UnitPrice
- CustomerID
- Country

---

## Project Workflow

### Data Loading

- Import dataset
- Explore data structure
- Check missing values

### Data Cleaning

- Remove missing Customer IDs
- Remove cancelled orders
- Remove negative quantities
- Remove invalid prices
- Create **TotalPrice = Quantity × UnitPrice**

###  Feature Engineering

Generate RFM metrics for each customer:

- **Recency** → Number of days since the customer's last purchase
- **Frequency** → Number of purchases made
- **Monetary** → Total amount spent

### Data Preprocessing

- Log Transformation
- StandardScaler

### Customer Segmentation

Apply **K-Means Clustering** to group customers based on purchasing behavior.

### Visualization

The notebook includes:

- Data Distribution
- Correlation Heatmap
- Elbow Method
- PCA Cluster Visualization
- Customer Segment Distribution

### Business Insights

Interpret customer clusters into business-friendly segments such as:

-  Champions
-  Loyal Customers
-  At Risk Customers
-  Lost/Hibernating Customers

---

## Output

The final report contains the following columns:

| Column | Description |
|---------|-------------|
| CustomerID | Unique Customer Identifier |
| Recency | Days since last purchase |
| Frequency | Number of purchases |
| Monetary | Total amount spent |
| Cluster | Cluster assigned by K-Means |
| Segment | Business-friendly customer segment |

---

##  Installation

Clone the repository

```bash
git clone https://github.com/your-username/customer-segmentation-analysis.git
```

Navigate to the project folder

```bash
cd customer-segmentation-analysis
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
Customer_Segmentation_Analysis.ipynb
```

---

##  Results

✔ Cleaned and processed retail transaction data.

✔ Calculated RFM metrics for every customer.

✔ Applied K-Means Clustering to identify customer groups.

✔ Visualized customer segments using PCA.

✔ Generated a final customer segmentation report.

---

##  Business Value

This project helps businesses:

- Identify high-value customers
- Improve customer retention
- Create personalized marketing campaigns
- Increase customer lifetime value
- Re-engage inactive customers
- Support data-driven business decisions

---

##  Future Enhancements

- Hyperparameter tuning for K-Means
- Compare with DBSCAN and Hierarchical Clustering
- Deploy using Streamlit
- Create an interactive Power BI dashboard
- Automate customer segmentation pipeline

---

##  Sample Output

The notebook generates:

- Customer Segment Distribution
- Elbow Curve
- PCA Cluster Plot
- RFM Analysis
- Final Customer Segmentation Report

---

##  Contributing

Contributions are welcome!

If you'd like to improve this project:

1. Fork the repository.
2. Create a new branch.
3. Commit your changes.
4. Open a Pull Request.

---

##  Author

**Krishna Rathor**

 Email: **krishna.rathore2256@gmail.com**

 LinkedIn: **https://www.linkedin.com/in/krishna-rathor-5bbb122a4/**

---

##  Support

If you found this project useful, please consider giving it a on GitHub.
It helps others discover the project and motivates further improvements.

---
**Made with  using Python, Machine Learning, and Data Analytics**
