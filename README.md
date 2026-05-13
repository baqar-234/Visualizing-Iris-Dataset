# Task 1: Exploring and Visualizing the Iris Dataset

> **Internship:** Data Science & Analytics — DevelopersHub Corporation  
> **Tools:** Python, Pandas, Matplotlib, Seaborn, Google Colab

---

## Task Objective

The goal of this task is to understand how to **load, inspect, and visualize** a real-world dataset using core Python data science libraries. No machine learning model is built — the focus is entirely on **data exploration and visualization skills**.

The dataset used is the famous **Iris Dataset**, which contains measurements of 150 iris flowers across 3 species:
- *Iris setosa*
- *Iris versicolor*
- *Iris virginica*

Each flower has 4 measured features: sepal length, sepal width, petal length, and petal width (all in cm).

---

## Approach

### 1. Data Loading & Inspection
- Loaded the dataset directly from `seaborn` — no external download required
- Inspected the dataset structure using `.shape`, `.columns`, and `.head()`
- Checked for missing values and reviewed the statistical summary using `.describe()`
- Confirmed a balanced dataset — 50 samples per species

### 2. Visualizations Created

| Visualization | Purpose |
|---------------|---------|
| Scatter Plot (Sepal) | Analyze relationship between sepal length and sepal width by species |
| Scatter Plot (Petal) | Analyze relationship between petal length and petal width by species |
| Pair Plot | View all feature combinations together across species |
| Histograms (4 features) | Examine the distribution of each individual feature |
| Histograms by Species | Compare distributions of each feature across the 3 species |
| Box Plots by Species | Detect outliers and compare spread of values per feature |
| Correlation Heatmap | Quantify linear relationships between all numeric features |

---

## Results & Insights

### Species Separability
- **Iris setosa** is completely separable from the other two species based on petal measurements alone — visible as a distinct cluster in all scatter plots.
- **Versicolor and Virginica** overlap slightly, making them harder to distinguish.

### Most Useful Features
- **Petal length and petal width** are the most discriminative features for identifying species. They show clear separation between groups.
- Sepal measurements, especially sepal width, show significant overlap across species and are less useful for classification.

### Correlations
- Petal length and petal width have an extremely high correlation of **0.96** — meaning they carry nearly the same information.
- Sepal length is also moderately correlated with both petal features (~0.87).
- Sepal width is the least correlated feature with the others.

### Distribution
- Petal length and petal width show a **bimodal distribution** across the full dataset because setosa has much smaller petals than the other two species.
- Sepal width is the only feature that appears roughly normally distributed.

### Outliers
- Box plots revealed **minimal outliers** across most features.
- Sepal width in *Iris setosa* contains a few outliers on the higher end.

---

## Dataset

| Property | Value |
|----------|-------|
| Source | Built into `seaborn` library |
| Load command | `sns.load_dataset('iris')` |
| Rows | 150 |
| Columns | 5 (4 features + 1 target) |
| Missing Values | None |

No download required — simply run the notebook in Google Colab.
