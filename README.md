Logistic Regression on Framingham Heart Study Dataset
📌 Overview
This project applies logistic regression to the Framingham Heart Study dataset to predict the likelihood of developing coronary heart disease (CHD) within 10 years (TenYearCHD as the target variable). Logistic regression is chosen as a baseline model for binary classification.

⚙️ Steps
Data Preparation

Load framingham_heart_study.csv.

Define features (risk factors: age, cholesterol, blood pressure, smoking, diabetes, etc.).

Target variable: TenYearCHD (0 = no CHD, 1 = CHD within 10 years).

Train/test split (80/20).

Model Training

Logistic Regression (sklearn.linear_model.LogisticRegression).

Fit on training data.

Evaluation

Confusion Matrix:

Code
[[952   2]
 [172   7]]
Accuracy: 0.846

Classification Report:

Class 0 (No CHD): Precision 0.85, Recall 1.00, F1-score 0.92

Class 1 (CHD): Precision 0.78, Recall 0.04, F1-score 0.07

Macro Avg: Precision 0.81, Recall 0.52, F1-score 0.50

Weighted Avg: Precision 0.84, Recall 0.85, F1-score 0.78

📊 Key Insights
The model achieves high overall accuracy (85%), driven by strong performance on the majority class (No CHD).

Recall for CHD cases is very low (0.04) → the model struggles to correctly identify positive cases.

This reflects class imbalance in the dataset (far fewer CHD cases than non-CHD).
