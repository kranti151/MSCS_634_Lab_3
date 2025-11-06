
# MSCS 634 – Lab 3: K-Means and K-Medoids Clustering

This lab explores and compares two popular clustering algorithms: K-Means and K-Medoids, using the Wine dataset. The goal is to understand their behavior, evaluate their performance using metrics like Silhouette Score and Adjusted Rand Index (ARI), and visualize their clustering results.

## Key Insights and Observations

- **K-Means Performance**: Achieved a Silhouette Score of 0.2849 and an ARI of 0.8975. K-Means tends to form more spherical clusters.
- **K-Medoids Performance**: Achieved a Silhouette Score of 0.2660 and an ARI of 0.7263. K-Medoids uses actual data points as cluster centers, making it more robust to outliers compared to K-Means.
- **Comparison**: In this specific case, K-Means showed a higher ARI, indicating better agreement with the true class labels of the Wine dataset. The Silhouette Scores were relatively close, suggesting similar levels of cluster compactness and separation for both algorithms on this dataset.
- **Algorithm Choice**: The choice between K-Means and K-Medoids depends on the dataset characteristics. K-Means is generally faster and suitable for large, clean datasets, while K-Medoids is more robust to noise and outliers, making it preferable for datasets with such characteristics or when clusters are not spherical.

## Challenges and Decisions

- **Data Preprocessing**: Standardizing the features using `StandardScaler` was a crucial step to ensure that all features contribute equally to the distance calculations, which are fundamental to both clustering algorithms.
- **K-Medoids Implementation**: Using the `pyclustering` library was necessary as K-Medoids is not directly available in scikit-learn. This involved calculating the distance matrix explicitly and providing initial medoids.
- **Visualization**: Principal Component Analysis (PCA) was used to reduce the data dimensionality to 2D for visualization purposes, allowing for a visual comparison of the clusters formed by each algorithm. A decision was made to handle potential errors in accessing K-Medoids cluster centers for plotting due to the library's structure.

This lab demonstrates the application and evaluation of K-Means and K-Medoids clustering algorithms, highlighting their strengths and weaknesses in the context of the Wine dataset.
