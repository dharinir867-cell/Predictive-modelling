# Predictive Modeling Using Machine Learning

## Project Overview

This project demonstrates a complete supervised machine learning workflow for predictive modeling. It uses the Breast Cancer Wisconsin Diagnostic dataset to predict whether a tumor diagnosis is benign or malignant based on measured cell nucleus features.

The repository is designed as a GitHub portfolio and internship-ready project with clean structure, clear notebook explanations, generated plots, saved model artifacts, and professional documentation.

## Dataset Details

- **Dataset:** Breast Cancer Wisconsin Diagnostic Dataset
- **Source:** Included with `scikit-learn`
- **Rows:** 569
- **Features:** 30 numerical medical measurement features plus one engineered categorical feature
- **Target:** `diagnosis`
- **Classes:** `benign`, `malignant`

The CSV version used by this project is stored at `dataset/breast_cancer_wisconsin.csv`.

## Technologies Used

- Python
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- joblib
- Jupyter Notebook

## Machine Learning Algorithms Used

- Linear Regression
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

Linear Regression is included as a regression-style baseline and evaluated with mean squared error. The remaining models are evaluated as classification models.

## Preprocessing Steps

- Checked dataset shape, data types, missing values, and duplicate rows
- Removed duplicate records
- Encoded categorical variables using one-hot encoding
- Imputed missing numerical values with median values
- Imputed missing categorical values with most frequent values
- Scaled numerical features using standard scaling
- Detected and capped numerical outliers using the IQR method
- Split data into training and testing sets using stratified sampling

## Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC AUC
- Confusion Matrix
- Mean Squared Error

## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score | ROC AUC | MSE |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.9825 | 0.9861 | 0.9861 | 0.9861 | 0.9950 | 0.0175 |
| Linear Regression | 0.9649 | 0.9595 | 0.9861 | 0.9726 | 0.9931 | 0.0570 |
| Random Forest | 0.9561 | 0.9589 | 0.9722 | 0.9655 | 0.9932 | 0.0439 |
| Decision Tree | 0.9035 | 0.9552 | 0.8889 | 0.9209 | 0.9021 | 0.0965 |

## Best Model

The best-performing model is **Logistic Regression**.

- Accuracy: **0.9825**
- Precision: **0.9861**
- Recall: **0.9861**
- F1-score: **0.9861**
- ROC AUC: **0.9950**

The trained best model is saved at `models/best_model.joblib`.

## Screenshots

### Class Balance
![Class Balance](images/class_balance.png)

### Feature Distributions
![Feature Distributions](images/feature_distributions.png)

### Correlation Heatmap
![Correlation Heatmap](images/correlation_heatmap.png)

### Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

### ROC Curve
![ROC Curve](images/roc_curve.png)

### Feature Importance
![Feature Importance](images/feature_importance.png)

### Prediction vs Actual
![Prediction vs Actual](images/prediction_vs_actual.png)

### Model Comparison
![Model Comparison](images/model_comparison.png)

## Conclusions and Insights

- The strongest model in this run was **Logistic Regression**, based primarily on F1-score, ROC AUC, and accuracy.
- The most important predictive features from the Random Forest model included: **worst radius, worst concave points, worst perimeter, mean concave points, worst area**.
- The dataset is relatively clean and well-structured, which supports strong benchmark performance.
- Because this is a medical dataset, model predictions should not be interpreted as clinical decisions without expert validation.

## Limitations

- The dataset is small compared with modern production healthcare datasets.
- The model was tested on a single train-test split.
- The dataset may not represent all patient populations.
- Additional clinical context is not included in the feature set.

## Future Improvements

- Add cross-validation for more stable model estimates
- Tune hyperparameters with GridSearchCV or RandomizedSearchCV
- Evaluate model calibration and decision thresholds
- Test on external datasets
- Build a simple Streamlit or Flask interface for interactive predictions

## How to Run

1. Clone the repository.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open and run:

```bash
jupyter notebook main.ipynb
```

## Project Structure

```text
predictive-modeling-project/
├── dataset/
│   └── breast_cancer_wisconsin.csv
├── images/
│   ├── class_balance.png
│   ├── confusion_matrix.png
│   ├── correlation_heatmap.png
│   ├── feature_distributions.png
│   ├── feature_importance.png
│   ├── model_comparison.png
│   ├── prediction_vs_actual.png
│   └── roc_curve.png
├── notebooks/
│   └── predictive_modeling_workflow.ipynb
├── models/
│   └── best_model.joblib
├── main.ipynb
├── model_performance.csv
├── README.md
└── requirements.txt
```
