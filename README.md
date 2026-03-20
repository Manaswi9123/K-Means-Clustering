# K-Means-Clustering
# 📂 Unsupervised Learning: K-Means Clustering

This repository explores **K-Means Clustering**, one of the most popular unsupervised machine learning algorithms. This project demonstrates how to automatically group data into $K$ distinct clusters based on feature similarities, even when the data has no predefined labels.

---

## 🛠️ The Clustering Stack
* **Python**: Core logic.
* **Scikit-Learn**: For the `KMeans` model and dataset generation.
* **Matplotlib & Seaborn**: For visualizing cluster assignments and centroids.
* **Pandas & NumPy**: For data structuring and distance calculations.

---

## 🧠 Key Concepts Implemented

### 1. The K-Means Algorithm
The model iteratively performs two steps:
1. **Assignment:** Assigns each data point to the nearest cluster center (centroid).
2. **Update:** Calculates the new mean of the points in each cluster and moves the centroid to that center point.

### 2. Finding the Optimal 'K' (The Elbow Method)
* How do we know how many clusters to use?
* I implemented the **Elbow Method** by plotting the **Inertia** (Sum of Squared Distances) against the number of clusters.
* The "elbow" point on the graph indicates the optimal balance between cluster count and model fit.

### 3. Centroid Visualization
* Successfully plotted the final centroids alongside the clustered data points to see how the algorithm "carved" the data into groups.

---

## 📈 Real-World Applications
K-Means is widely used in industry for:
* **Customer Segmentation:** Grouping customers by purchasing behavior for targeted marketing.
* **Inventory Categorization:** Grouping products based on sales frequency.
* **Anomaly Detection:** Identifying data points that don't fit into any cluster (potential fraud).

---

## 🚀 How to Run

1. **Clone the repo:**
   ```bash
   git clone [https://github.com/Manaswi9123/Python-DataScience-Fundamentals.git](https://github.com/Manaswi9123/Python-DataScience-Fundamentals.git)
