# 🛍️ Customer Segmentation using K-Means Clustering

An unsupervised machine learning project that groups customers into distinct segments based on their behavior — without using any labeled data.

## 🚀 Project Overview
This project demonstrates a full unsupervised learning workflow:
- Scaling features for clustering
- Using the **Elbow Method** to find the optimal number of clusters
- Training a **K-Means** clustering model
- Evaluating cluster quality with the **Silhouette Score**
- Visualizing customer segments

## 🧠 Tech Stack
- Python
- Pandas & NumPy
- Scikit-learn (KMeans, StandardScaler, silhouette_score)
- Matplotlib

## 📊 What It Does
1. Generates/loads customer data (e.g. annual income & spending score)
2. Scales the features
3. Uses the elbow method to determine the best number of clusters
4. Trains a K-Means model to segment customers
5. Evaluates clustering quality using the silhouette score
6. Visualizes the customer segments with a scatter plot and centroids

## ▶️ How to Run
```bash
pip install pandas numpy scikit-learn matplotlib
python customer_segmentation.py
```
Or run it cell-by-cell in Google Colab / Jupyter Notebook.

## 📈 Example Output
- Elbow plot to identify optimal cluster count
- Silhouette score to measure cluster quality
- Scatter plot showing distinct customer segments with centroids

## 🔮 Future Improvements
- Use a real-world dataset (e.g. Mall Customer Segmentation Dataset from Kaggle)
- Try other clustering algorithms (DBSCAN, Hierarchical Clustering)
- Add PCA for visualizing high-dimensional customer data

## 📌 Key Learning
This project introduces **unsupervised learning** — finding hidden patterns and groups in data with no predefined labels, a key technique in marketing analytics and customer insights.

---
⭐ If you found this useful, feel free to star the repo!
