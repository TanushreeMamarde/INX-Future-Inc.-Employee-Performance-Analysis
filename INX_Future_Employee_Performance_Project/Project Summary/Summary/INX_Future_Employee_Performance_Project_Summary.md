# Project Summary – Employee Performance Analysis
## INX Future Inc.

### 1. Study Objective

The objective of this project is to analyze employee performance at INX Future Inc., identify department-wise performance patterns, determine the most important factors associated with employee performance, develop a machine learning model to predict performance ratings, and recommend actions to improve employee performance.

### 2. Dataset

The project uses the supplied INX Future Inc. Employee Performance dataset. The main employee data sheet contains **1,200 employee records and 28 columns**. The target variable is `PerformanceRating`, which contains three rating classes: **2, 3 and 4**.

### 3. Methodology

The analysis included data inspection, duplicate and missing-value checks, exploratory data analysis, and department-wise performance comparisons. Numerical features were imputed and scaled, while categorical features were imputed and one-hot encoded using a `ColumnTransformer` and machine learning pipeline.

A stratified train-test split was used, followed by five-fold stratified cross-validation. Random Forest, Extra Trees and Gradient Boosting classifiers were compared using Macro F1. The selected model was evaluated on the test set using accuracy, macro precision, macro recall, macro F1 and a confusion matrix. Permutation importance was used to identify the most predictive features.

### 4. Department-wise Performance

| Department | Employee Count | Average Performance Rating |
|---|---:|---:|
| Development | 361 | 3.086 |
| Data Science | 20 | 3.050 |
| Human Resources | 54 | 2.926 |
| Research & Development | 343 | 2.921 |
| Sales | 373 | 2.861 |
| Finance | 49 | 2.776 |

**Insight:** Development recorded the highest average performance rating (3.086), followed by Data Science (3.050). Finance recorded the lowest average rating (2.776), followed by Sales (2.861). Finance and Sales may therefore be priorities for further investigation and focused employee support. Department averages should be interpreted alongside employee counts.

### 5. Model Comparison and Results

| Model | Best CV Macro F1 | Test Accuracy | Test Macro Precision | Test Macro Recall | Test Macro F1 |
|---|---:|---:|---:|---:|---:|
| Gradient Boosting | 0.8929 | 0.9292 | 0.9261 | 0.8623 | 0.8906 |
| Random Forest | 0.8840 | 0.9292 | 0.9405 | 0.8404 | 0.8807 |
| Extra Trees | 0.7471 | 0.8542 | 0.8396 | 0.7074 | 0.7475 |

**Selected model: Gradient Boosting.** It achieved the highest cross-validation Macro F1 (0.8929) and test Macro F1 (0.8906). Its test accuracy was 92.92%. Random Forest also achieved 92.92% accuracy, but its Macro F1 was lower.

The Gradient Boosting confusion matrix showed:
- Rating 2: 33 of 39 employees were correctly classified; 6 were predicted as rating 3.
- Rating 3: 170 of 175 employees were correctly classified; 4 were predicted as rating 2 and 1 as rating 4.
- Rating 4: 20 of 26 employees were correctly classified; 6 were predicted as rating 3.

Overall, **223 of 240 test records** were correctly classified.

### 6. Top Three Predictive Factors

Permutation importance for the selected Gradient Boosting model identified the following top three features:

| Rank | Feature | Mean Permutation Importance |
|---|---|---:|
| 1 | Employee Environment Satisfaction (`EmpEnvironmentSatisfaction`) | 0.2915 |
| 2 | Last Salary Hike Percentage (`EmpLastSalaryHikePercent`) | 0.2593 |
| 3 | Years Since Last Promotion (`YearsSinceLastPromotion`) | 0.0924 |

**Insight:** Employee environment satisfaction, last salary hike percentage and years since last promotion were the three strongest predictive features in this model. These results indicate predictive associations; they do not establish that these factors cause changes in performance.

### 7. Recommendations

1. **Improve the work environment:** Gather regular employee feedback, identify workplace concerns and take practical steps to improve employee environment satisfaction.
2. **Review salary progression:** Review salary hike practices for consistency and transparency, taking role and performance context into account.
3. **Support career progression:** Provide clear promotion criteria, development plans and regular career discussions, particularly where employees have had a long period without promotion.
4. **Investigate department-level differences:** Explore the reasons for lower average ratings in Finance and Sales before deciding on interventions. Consider workload, role expectations, resources, training and management support.
5. **Provide targeted development support:** Use employee feedback and role-specific skill assessments to plan coaching and training rather than relying only on predicted ratings.

### 8. Limitations and Responsible Use

The dataset is observational, and permutation importance reflects the selected model's predictive behaviour rather than causal relationships. Model predictions should not be used as the sole basis for employee appraisal, disciplinary action, promotion or other high-impact decisions.

The project brief mentions using a model to support hiring. However, several available predictors describe current employees after joining the organization, such as environment satisfaction, salary hike percentage and years since last promotion. These features would not be available at the point of hiring. Therefore, this model is intended for analysis of the supplied employee data and is **not validated for pre-employment candidate selection**. A separate dataset containing appropriate pre-hire features, along with fairness and validity checks, would be required for that purpose.

### 9. Conclusion

The analysis found differences in average performance ratings across departments, with Development recording the highest average and Finance the lowest. Gradient Boosting was the strongest of the three tested models based on Macro F1, achieving 92.92% test accuracy and 0.8906 test Macro F1. Employee environment satisfaction, last salary hike percentage and years since last promotion were the top three predictive factors. INX Future Inc. can use these findings to guide further investigation, employee feedback, career development and targeted support while ensuring that model predictions are not treated as definitive judgments about individual employees.
