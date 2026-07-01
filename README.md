# Task 11: Principal Component Analysis (PCA)

## Internship Details
- **Organization:** Edutech Solution
- **Program:** Data Science Internship
- **Task:** Task 11 — PCA

## Objective
Apply PCA on Wine dataset to reduce 13 features to 2D
and visualize explained variance.

## Dataset Used
- **Name:** Wine Dataset (sklearn built-in)
- **Rows:** 178 | **Features:** 13

## Tools & Libraries
Python, Pandas, NumPy, Scikit-learn, Matplotlib

## Steps Performed
1. Loaded Wine dataset from sklearn
2. Scaled features using StandardScaler
3. Applied PCA to all components
4. Analyzed explained variance ratio
5. Plotted variance plot (individual + cumulative)
6. Reduced to 2 components for 2D visualization
7. Saved transformed dataset

## Key Findings
- First 2 PCs explain ~55% variance
- First 7 PCs explain ~95% variance
- 3 wine classes clearly separable in 2D

## Files
| File | Description |
|------|-------------|
| task11_pca.ipynb | Full notebook |
| variance_plot.png | Explained variance plot |
| pca_2d_plot.png | 2D scatter plot |
| transformed_dataset.csv | PCA transformed data |
| README.md | Documentation |

## Learning Outcome
Understood dimensionality reduction, explained variance,
and how PCA handles high-dimensional data complexity.
