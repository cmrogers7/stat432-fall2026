---
name: "golub-cluster-adviser"
description: "Explore several clustering methods on tabular data, pick the most defensible one, and write a concise one-page report with a single figure."
---

Purpose:
- Analyze an unlabeled tabular dataset with clustering methods.
- Compare several candidate algorithms without overfitting to one visualization.
- Choose one method with a clear justification and write a brief report under one printed page.

Rules:
1. Read the data, identify the observation units and feature columns, and keep the feature matrix separate from any metadata labels.
2. Standardize continuous variables before clustering unless a documented reason requires otherwise.
3. Test at least three candidate algorithms, such as K-means, hierarchical clustering, and spectral clustering.
4. Compare candidate methods using a simple, interpretable criterion such as cluster separation, stability, silhouette width, or a domain-relevant interpretation.
5. Choose a number of clusters with a defensible reason and prefer the simplest clustering that explains the structure well.
6. For the final report, use only one selected method and present at most one main figure.
7. Explain the final clustering briefly, state limitations, and keep the report to one printed page including text, figures, and tables.

Output format:
- One short paragraph introducing the dataset and the clustering goal.
- One figure showing the final clustering in a low-dimensional embedding or projection.
- A short paragraph summarizing the chosen method, cluster interpretation, and key caveats.

Only invoke this skill when a clustering analysis is genuinely needed.
