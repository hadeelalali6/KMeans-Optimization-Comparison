# K-Means Optimization Comparison

## 1. Project Overview

This project investigates how different optimization algorithms affect the performance of K-Means clustering.

The main objective is to compare five optimization methods for updating K-Means centroids using the same dataset, initial centroids, and experimental settings.

The five optimization algorithms are:

1. Full-Batch Gradient Descent
2. Stochastic Gradient Descent (SGD)
3. Mini-Batch Gradient Descent
4. RMSprop
5. Adam

Each algorithm is implemented in a separate Jupyter Notebook. The comparison focuses on clustering quality, convergence behavior, number of updates, and execution time.

## 2. Dataset Description

The project uses the **Mall Customer Segmentation Dataset**, which contains 200 customer records and five original columns:

- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

Two numerical features are selected for clustering:

- **Annual Income (k$):** The customer's annual income in thousands of dollars.
- **Spending Score (1-100):** A score representing the customer's spending behavior.

CustomerID, Gender, and Age are not used as clustering features.

The selected features are standardized using `StandardScaler` before applying K-Means.

The dataset contains 200 observations and no missing values.

## 3. Project Workflow

The project follows these main steps:

1. **Data Loading:** Load the Mall Customer Segmentation dataset using Pandas.
2. **Feature Selection:** Select Annual Income and Spending Score as the two clustering features.
3. **Data Scaling:** Apply StandardScaler to standardize the selected features.
4. **Centroid Initialization:** Initialize five centroids using K-Means++ with random state 42. The same initial centroids are used in all five notebooks.
5. **Clustering:** Assign each customer to the nearest centroid and update centroid positions using one of the five optimization algorithms.
6. **Convergence Checking:** Evaluate inertia stability and the full-data gradient to determine whether the algorithm has converged.
7. **Evaluation:** Calculate Silhouette Score, Inertia, and execution time.
8. **Visualization:** Display the final customer clusters and their centroid locations.

The number of clusters is set to **K = 5** in all experiments.

## 4. Optimization Algorithms

| Algorithm | Update Strategy |
|---|---|
| Full-Batch Gradient Descent | Uses all 200 customers to calculate each gradient and performs one update per epoch. |
| SGD | Uses one customer per update, resulting in 200 updates per epoch. |
| Mini-Batch Gradient Descent | Uses batches of 20 customers, resulting in 10 updates per epoch. |
| RMSprop | Uses mini-batches and adapts updates using a moving average of squared gradients. |
| Adam | Combines momentum and adaptive learning rates using first and second gradient moments. |

All five methods optimize the K-Means clustering objective, but use different centroid update strategies.

## 5. Experimental Configuration

The following settings are shared across the five notebooks:

| Setting | Value |
|---|---|
| Dataset | Mall Customer Segmentation |
| Number of observations | 200 |
| Selected features | Annual Income, Spending Score |
| Scaling | StandardScaler |
| Number of clusters (K) | 5 |
| Random state | 42 |
| Maximum epochs | 300 |
| Convergence patience | 5 stable epochs |
| Inertia tolerance | 0.0001 |
| Gradient tolerance | 0.01 |
| Learning rates tested | 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0 |
| Timing repetitions | 20 |

The Mini-Batch size is 20 for Mini-Batch GD, RMSprop, and Adam. SGD uses one customer per update, while Full-Batch GD uses all 200 customers.

The learning rate is selected through a search procedure. The selected value is the one requiring the fewest epochs among converged runs whose inertia is within 0.1% of the lowest converged inertia.

## 6. Evaluation Metrics

The algorithms are evaluated using:

- **Silhouette Score:** Measures how well customers fit within their assigned clusters compared with other clusters. Higher values indicate better-separated clusters.
- **Inertia (WCSS):** Measures the sum of squared distances between customers and their assigned centroids. Lower values indicate more compact clusters.
- **Execution Time:** Measures the time required by the optimization procedure.
- **Number of Epochs:** Counts the complete passes over the dataset.
- **Number of Updates:** Counts the individual centroid update steps.
- **Convergence Status:** Indicates whether the algorithm satisfied the convergence conditions.

Execution time is measured over 20 repeated runs, and the median is reported to reduce the effect of timing fluctuations. The timed section includes optimization updates and convergence-related checks, but excludes learning-rate search, evaluation, and plotting.

## 7. Results and Comparison

The final results from the five notebooks are summarized below:

| Optimization Algorithm | Silhouette Score | Inertia | Median Execution Time (s) | Epochs | Updates |
|---|---:|---:|---:|---:|---:|
| Full-Batch GD | 0.5547 | 65.570 | 0.0049 | 27 | 27 |
| SGD | 0.5547 | 65.575 | 0.1965 | 20 | 4,000 |
| Mini-Batch GD | 0.5547 | 65.574 | 0.0201 | 16 | 160 |
| RMSprop | 0.5547 | 65.572 | 0.0213 | 15 | 150 |
| Adam | 0.5547 | 65.572 | 0.0260 | 15 | 150 |

### Main Observations

- All five algorithms achieved the same Silhouette Score when rounded to four decimal places.
- Full-Batch GD achieved the shortest execution time, with 0.0049 seconds.
- SGD required the longest execution time because it performed 4,000 updates.
- Mini-Batch GD required 160 updates and achieved a median execution time of 0.0201 seconds.
- RMSprop and Adam converged after 15 epochs and achieved the same reported inertia.
- All five algorithms produced the same cluster-size distribution: 81, 39, 22, 35, and 23 customers.

The comparison results are also saved in `Results/optimization_comparison.csv`, with a visual comparison available in `Results/comparison_plot.png`.

## 8. Cluster Interpretation and Customer Segmentation

After applying K-Means with K = 5, the customers were divided into five clusters based on their Annual Income and Spending Score.

The final cluster centroids were converted back to the original feature scale to make the customer segments easier to interpret.

The following table presents the cluster characteristics and their corresponding customer counts:

| Cluster | Annual Income (k$) | Spending Score | Number of Customers | Customer Segment |
|---|---:|---:|---:|---|
| Cluster 0 | 55.19 | 49.65 | 81 | Medium Income, Medium Spending |
| Cluster 1 | 86.55 | 82.14 | 39 | High Income, High Spending |
| Cluster 2 | 25.74 | 79.37 | 22 | Low Income, High Spending |
| Cluster 3 | 88.03 | 17.12 | 35 | High Income, Low Spending |
| Cluster 4 | 26.39 | 20.80 | 23 | Low Income, Low Spending |

### Cluster Descriptions

- **Cluster 0 – Medium Income, Medium Spending:** Customers with moderate annual income and moderate spending behavior. This is the largest customer segment, containing 81 customers.
- **Cluster 1 – High Income, High Spending:** Customers with high annual income and high spending scores. They represent a high-value customer segment.
- **Cluster 2 – Low Income, High Spending:** Customers with relatively low annual income but high spending scores, indicating higher spending behavior compared with their income level.
- **Cluster 3 – High Income, Low Spending:** Customers with high annual income but relatively low spending scores, indicating that higher income does not necessarily correspond to higher spending.
- **Cluster 4 – Low Income, Low Spending:** Customers with relatively low annual income and low spending scores, representing a lower-spending customer segment.

These interpretations are based on the final centroid positions in the original feature scale. The cluster numbers are algorithm-generated identifiers, not predefined customer categories or rankings.

The five optimization algorithms produced the same cluster-size distribution, indicating that they assigned the same number of customers to each cluster.

## 9. Conclusion

The experiments show that the five optimization algorithms produced very similar clustering quality on the Mall Customer Segmentation dataset.

All methods achieved a Silhouette Score of 0.5547 when rounded to four decimal places, and they produced the same final cluster-size distribution.

The cluster analysis also identified five distinct customer segments based on annual income and spending behavior, ranging from medium-income and medium-spending customers to high-income and high-spending customers.

Full-Batch Gradient Descent achieved the shortest execution time because it performed only one update per epoch. However, SGD required the largest number of updates and had the longest execution time.

Mini-Batch Gradient Descent provided a compromise between update frequency and execution time. RMSprop and Adam also converged in fewer epochs, with similar clustering results.

Overall, the experiments demonstrate that different optimization strategies can reach very similar clustering solutions while requiring different numbers of updates and execution times.
