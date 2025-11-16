# Heart-Disease-Prediction
❤️ Heart Disease Prediction Analysis
This notebook performs a classification analysis to predict heart disease using a dataset (heart.csv). It includes data loading, exploratory analysis, model training (Random Forest & Logistic Regression), and performance evaluation.

📂 1. Data Loading & Initial Inspection
Steps:
- 🔗 Mount Google Drive to access the dataset.
- 📄 Load heart.csv into a pandas DataFrame.
- 👀 Display first 5 rows: df.head()
- 🏷️ Print column names: df.columns
- 🧾 Show data info: df.info() to check types and missing values.
Additional Suggestions:
- ✅ Check for duplicates: df.duplicated().sum()
- 📊 Summary statistics: df.describe()
- 🧼 Handle missing/null values if any.
- ---

🔍 2. Exploratory Data Analysis (EDA): Pairplot
Purpose: Visualize relationships between numerical features (excluding target).
Insights:
- 📈 Scatter plots reveal linear/non-linear trends.
- 📊 Diagonal histograms/KDE plots show feature distributions.
- 🔗 Detect multicollinearity or redundant features.
Additional Suggestions:
- 🎯 Use sns.heatmap(df.corr()) for correlation matrix.
- 🧠 Consider feature engineering based on insights.
- ---

🌲 3. Random Forest Classification
Steps:
- 🧪 Split data: 80% train / 20% test.
- 🛠️ Train RandomForestClassifier.
- 📈 Predict and evaluate.
## 🌲 Random Forest Performance Metrics

| Metric       | Value   |
|--------------|---------|
| ✅ Accuracy   | 0.9854  |
| 🎯 Precision  | 1.0000  |
| 🔁 Recall     | 0.9709  |
| ⚖️ F1-Score   | 0.9852  |

🧊 Confusion Matrix: Visualized using heatmap.
Additional Suggestions:
- 🔍 Feature importance: model.feature_importances_
- 🧪 Cross-validation for robustness.

-   <img width="683" height="547" alt="image" src="https://github.com/user-attachments/assets/e730d05f-9941-4d9d-848a-d509b13f8955" />
- ---

📉 4. Logistic Regression Classification
Steps:
- 🛠️ Train LogisticRegression.
- 📈 Predict and evaluate.
- 
## 📋 Logistic Regression Performance Metrics

| Metric       | Value   |
|--------------|---------|
| ✅ Accuracy   | 0.7854  |
| 🎯 Precision  | 0.7438  |
| 🔁 Recall     | 0.8738  |
| ⚖️ F1-Score   | 0.8036  |

🧊 Confusion Matrix: Visualized using heatmap.
Additional Suggestions:
- 📐 Check model coefficients: model.coef_
- 🧮 Regularization tuning (C parameter).
- 

<img width="683" height="547" alt="image" src="https://github.com/user-attachments/assets/dcd4da6f-93cd-420a-b824-51fcfd6cf809" />

- ---

📊 5. ROC Curve Analysis
Steps:
- 🔮 Predict probabilities.
- 📉 Compute FPR & TPR using roc_curve.
- 📐 Calculate AUC using auc.
- 🖼️ Plot ROC curves for both models.
## 📊 Model Performance: AUC Scores

| Model             | AUC Score |
|------------------|-----------|
| 🌲 Random Forest  | **1.00**  |
| 📉 Logistic Reg.  | **0.88**  |

<img width="846" height="701" alt="image" src="https://github.com/user-attachments/assets/31bb697f-ef4a-4035-ab18-e12270c0ef63" />


## Conclusion:
- 🏆 Random Forest shows superior classification performance with perfect AUC.
- 📉 Logistic Regression provides a solid baseline but underperforms compared to ensemble methods.

🧠 Final Thoughts & Next Steps
- 🔍 Try other models: XGBoost, SVM, KNN.
- 🧪 Perform hyperparameter tuning (GridSearchCV).
- 📊 Use SHAP or LIME for model interpretability.
- 🧬 Consider domain-specific feature selection.
- 📈 Deploy model using Flask or Streamlit for real-time prediction.

