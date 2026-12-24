# K-Means Optimization Comparison

## Project Overview

This project investigates how different optimization algorithms affect the performance of K-Means clustering.

The main objective is to compare five optimization methods for updating K-Means centroids and evaluate their clustering results using the same dataset and experimental settings.

The five optimization algorithms are:

1. Full-Batch Gradient Descent
2. Stochastic Gradient Descent (SGD)
3. Mini-Batch Gradient Descent
4. RMSprop
5. Adam

Each algorithm is implemented in a separate Jupyter Notebook to make the comparison clear and organized.

## Dataset

The project uses the **Mall Customer Segmentation Dataset**, which contains information about 200 customers.

Two numerical features are selected for clustering:

- **Annual Income (k$):** The customer's annual income in thousands of dollars.
- **Spending Score (1-100):** A score representing the customer's spending behavior.

The selected features are standardized using `StandardScaler` before clustering.

`CustomerID` and `Gender` are not used as clustering features.

## Optimization Algorithms

The project applies five different optimization methods to update the K-Means centroids.

| Algorithm | Description |
|---|---|
| Full-Batch GD | Updates centroids using all observations in each update. |
| SGD | Updates centroids using one observation at a time. |
| Mini-Batch GD | Updates centroids using small batches of observations. |
| RMSprop | Adjusts the learning rate using a moving average of squared gradients. |
| Adam | Combines momentum and adaptive learning rates to update centroids. |

All five methods optimize the K-Means clustering objective, but use different update strategies.

## Experimental Settings

To ensure a consistent comparison, the following settings are shared across the notebooks:

| Setting | Value |
|---|---|
| Dataset | Mall Customer Segmentation |
| Number of observations | 200 |
| Selected features | Annual Income, Spending Score |
| Scaling | StandardScaler |
| Number of clusters (K) | 5 |
| Random state | 42 |
| Maximum epochs | 300 |
| Mini-batch size | 20 |

Optimizer-specific parameters, such as learning rates, are configured separately where necessary.

## Evaluation Metrics

The algorithms are evaluated using the following metrics:

- **Silhouette Score:** Measures how well observations fit within their assigned clusters compared with other clusters. Higher values indicate better-separated clusters.
- **Inertia (WCSS):** Measures the within-cluster sum of squared distances. Lower values indicate more compact clusters.
- **Execution Time:** Measures the time required by the optimization procedure.
- **Number of Epochs:** Counts the complete passes over the dataset.
- **Number of Updates:** Counts the individual optimizer update steps.

Execution time is measured over repeated runs, and the median is reported to reduce the effect of timing fluctuations.





## Results and Comparison

The final evaluation results are collected in:

`Results/optimization_comparison.csv`

A visual comparison is provided in:

`Results/comparison_plot.png`

These files summarize the performance of the five optimization algorithms using the same clustering evaluation metrics.

The results help illustrate how different optimization strategies affect centroid updates, convergence behavior, execution time, and clustering quality.

## Conclusion

This project provides a comparative study of five optimization algorithms applied to K-Means centroid optimization.

By keeping the dataset, selected features, and number of clusters consistent, the project focuses on understanding the differences between optimization strategies and their impact on clustering performance.

The comparison demonstrates that different optimization algorithms can produce similar clustering quality while differing in their update procedures, convergence behavior, and computational cost.
