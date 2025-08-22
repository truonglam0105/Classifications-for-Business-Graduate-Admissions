Description
This project builds classification models to predict MBA graduate admissions outcomes (Admit, Borderline, Do Not Admit) using applicant features such as GPA and GMAT scores.

Dataset

Historical admissions dataset with applicant attributes (academic and test scores).

Preprocessed in R with train/test splits.

Methods

Support Vector Classifier (SVC)

Support Vector Machine (Polynomial, RBF, Sigmoid kernels)

10-fold Cross-Validation for hyperparameter tuning

Results

Polynomial SVM (degree 3) achieved 93.3% accuracy

Outperformed baseline models (Linear, RBF, Sigmoid ~80%)

Evaluation with confusion matrices, sensitivity, specificity

How to Run

Scripts available in R (.R files)

Install dependencies: tidyverse, caret, e1071

Future Work

Apply ensemble methods (e.g., Random Forest, XGBoost)

Expand dataset with demographic/economic features
