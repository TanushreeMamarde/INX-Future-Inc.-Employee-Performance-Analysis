# Analysis Plan

1. Inspect dataset dimensions, data types, missing values, duplicates and target distribution.
2. Perform exploratory analysis of performance rating by department and selected employee attributes.
3. Prepare numeric and categorical features using imputation, scaling and one-hot encoding in a leakage-safe pipeline.
4. Compare multiclass classifiers using stratified cross-validation and macro-F1.
5. Evaluate the selected model on a held-out test set using accuracy, macro precision, macro recall, macro-F1, classification report and confusion matrix.
6. Use permutation importance on the held-out set to identify the three strongest predictive factors.
7. Translate supported findings into practical, non-punitive recommendations.

Feature importance is predictive, not causal. Hiring use requires a separate pre-employment feature set.
