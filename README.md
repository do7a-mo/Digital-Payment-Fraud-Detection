# Digital Payment Fraud Detection using Machine Learning

## Overview
This project focuses on detecting fraudulent digital payment transactions using Machine Learning and advanced feature engineering techniques.

The project applies data preprocessing, feature engineering, dimensionality reduction, and XGBoost classification to identify suspicious financial transactions with high accuracy.

---

## Project Objectives
- Detect fraudulent transactions
- Handle imbalanced datasets
- Engineer meaningful risk-related features
- Compare baseline and PCA-based models
- Evaluate fraud detection performance using multiple metrics

---

## Dataset
Dataset Used:
- Digital Payment Fraud Detection Benchmark Dataset

Target Column:
- `is_fraud`
    - 0 → Legitimate Transaction
    - 1 → Fraudulent Transaction

The dataset contains:
- Transaction information
- Device information
- Risk scores
- Spending behavior
- Geo-location features
- Merchant risk indicators

---

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

---

## Project Workflow

### 1. Data Loading
The dataset was loaded and inspected for:
- Shape
- Missing values
- Fraud distribution
- Feature types

---

### 2. Data Cleaning
Several unnecessary columns were removed, including:
- Transaction IDs
- Customer IDs
- Merchant IDs
- Transaction timestamps

Categorical features were converted into category datatype.

---

### 3. Feature Engineering
New meaningful features were created to improve fraud detection performance.

Engineered features include:

### Amount-to-Average Ratio
```python
transaction_amount / avg_monthly_spend

Failed Transaction Risk
failed_txn_count_24h * ip_risk_score
Distance-Amount Interaction
geo_distance_from_last_txn * transaction_amount
Total Risk Score
merchant_risk_score + ip_risk_score + post_auth_risk_score
Exploratory Data Analysis (EDA)

The project includes:

Fraud distribution analysis
Correlation analysis
Feature importance visualization
Performance comparison charts
Data Splitting

The dataset was split using Stratified Train-Test Split to preserve fraud distribution because the dataset is highly imbalanced.

train_test_split(
    stratify=y
)
Feature Scaling

Numerical features were standardized using:

StandardScaler
Machine Learning Model
XGBoost Classifier

The main model used in the project is:

XGBClassifier

The model was optimized using:

learning_rate
max_depth
min_child_weight
subsample
colsample_bytree
scale_pos_weight

Special handling was added for imbalanced fraud classes.

Dimensionality Reduction
PCA (Principal Component Analysis)

PCA was applied to reduce dimensionality while preserving variance.

Two approaches were tested:

PCA with 95% variance preservation
PCA with fixed 10 components
Model Evaluation

The models were evaluated using:

Accuracy
Precision
Recall
F1-Score
ROC-AUC Score
Confusion Matrix
Results
Baseline Model (Without PCA)
Accuracy: 99.99%
Fraud Recall: 99.90%
Fraud F1-Score: 99.64%
AUC Score: 1.00
PCA Model
Accuracy: 97.46%
Fraud Recall: 64.99%
Fraud F1-Score: 45.41%
AUC Score: 0.94
Key Findings
The baseline XGBoost model achieved extremely high fraud detection performance.
PCA reduced model performance significantly.
Feature engineering played a major role in improving results.
Handling class imbalance was critical for fraud recall performance.
Visualizations Included
Correlation Heatmaps
Feature Importance Charts
Model Performance Comparison
Confusion Matrix
Future Improvements
Hyperparameter tuning using GridSearchCV
Deep Learning approaches
Real-time fraud detection system
Model deployment using Streamlit or Flask
SHAP explainability integration
