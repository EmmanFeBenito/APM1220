# Formative Assessment 6: Discrimination and Classification (LDA and QDA)

**Dataset:** UCI Seeds Dataset - https://archive.ics.uci.edu/dataset/236/seeds

## Description
Classifies three wheat varieties (Kama, Rosa, Canadian) from seven geometrical kernel measurements using Linear and Quadratic Discriminant Analysis. The analysis covers exploratory analysis, Mardia's multivariate normality test, Box's M-test, a stratified 70/30 split, confusion-matrix metrics (accuracy, sensitivity, specificity), repeated 10-fold cross-validation, and an LDA vs QDA comparison.

## Reproducing the results
1. Open the notebook in Google Colab (or Jupyter) with Python 3.
2. Requirements: numpy, pandas, matplotlib, seaborn, scipy, scikit-learn.
3. Place `seeds_dataset.txt` (from the UCI repository) in the same folder as the notebook, or upload it to the Colab Files panel, then run Runtime > Run all.
4. Export to PDF with an external site (site used was runcell.dev
