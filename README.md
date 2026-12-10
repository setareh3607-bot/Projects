# AI Projects Portfolio
# Telco Customer Churn Prediction

Classification of customer churn using KNN, Decision Trees, and Clustering.

## Notebooks
| Notebook | Topic | Key Result |
|---|---|---|
| `02_knn.ipynb` | K-Nearest Neighbors | Test Accuracy: **0.903** |
| `04_decision_trees.ipynb` | Decision Tree (max_depth=3) | Accuracy: **0.94** vs Logistic 0.59 |
| `05_clustering.ipynb` | K-Means + Silhouette | Silhouette score: **0.83** (k=3) |

## Dataset
Synthetic tav-hormone dataset (baby sex classification by hormone level).  
Blobs: `make_blobs(n_samples=300, centers=3)` · Moons: `make_moons(n_samples=300, noise=0.07)`

## Methods
- KNN with train/test split
- Decision Tree with Gini impurity & information gain
- From-scratch K-Means → sklearn KMeans (inertia: 382 → 58 → 12.5)
- Silhouette score over k=2..8

## Stack
Python · scikit-learn · NumPy · Matplotlib
