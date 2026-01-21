# Mall Customers Dataset Clustering Using DBSCAN Algorithm

## Project Overview
This project performs **customer segmentation and pattern analysis** on the **Mall Customers Dataset** using the **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)** algorithm.

DBSCAN is an **unsupervised machine learning algorithm** that groups customers based on data density and is capable of identifying **outliers (noise)** without requiring the number of clusters to be specified in advance.

---

## Objectives
- To analyze customer data from a mall dataset
- To apply DBSCAN for density-based clustering
- To identify natural customer groups
- To detect noise and outlier customers
- To understand customer behavior patterns

---

## Dataset Description
The dataset used in this project is **Mall_Customers.csv**.

### Dataset Characteristics
- Type: Structured tabular data
- Domain: Retail / Customer Analytics
- Learning Type: Unsupervised Learning
- Task: Clustering
- Format: CSV

Each row represents a customer, and each column represents a customer attribute.

### Common Columns in the Dataset
- `CustomerID` – Unique customer identifier
- `Gender` – Customer gender
- `Age` – Age of the customer
- `Annual Income (k$)` – Annual income in thousands
- `Spending Score (1–100)` – Customer spending behavior score

The dataset is loaded using Pandas:

```python
import pandas as pd
data = pd.read_csv('Mall_Customers.csv')
