# Uncovering Academic Profiles via Dimensionality Reduction

## Problem statement
Compress the grades of 100 students in eight subjects into 2 or 3 dimensions and identify academic profiles. Grades are standardised, reduced with PCA and t-SNE, and coloured by K-Means groups (k = 4).

## Summary of findings
- PC1 (65.2% of variance) is overall academic performance.
- PC2 (22.6%) is band and physical education.
- PC3 (8.2%) separates STEM from humanities and languages.
- Two components keep 87.8% of the variance, three keep 96.0%.
- t-SNE (perplexity 15, learning rate 50) preserves neighbourhoods better than 2D PCA (trustworthiness 0.988 vs 0.968). PCA is easier to explain.

| Profile | Students | STEM average | Humanities and language average |
|---|---|---|---|
| High achievers | 9 | about 86 | about 91 |
| Mid academic, stronger band/PE | 22 | about 58 | about 73 |
| Mid academic, lower band/PE | 25 | about 55 | about 74 |
| Needs academic support | 44 | about 43 | about 47 |

## Business recommendations
- Offer tutoring across all core subjects to the 44 students needing support, starting with the weakest.
- Give the two mid groups targeted STEM help, as their STEM grades trail their humanities grades.
- Offer enrichment to the high achievers.
- Use the profiles to guide advisor conversations, not to stream students automatically.

## Limitations
The sample is small (100) and the groups overlap (silhouette about 0.35). No separate STEM-specialist group emerged. Average STEM grades are lower than humanities grades across the whole class, which may reflect harder grading.

## How to run
    pip install pandas numpy matplotlib seaborn scikit-learn jupyter
    jupyter notebook

Keep `student_grades.csv` beside `01_PCA.ipynb` and `02_tSNE.ipynb`.
