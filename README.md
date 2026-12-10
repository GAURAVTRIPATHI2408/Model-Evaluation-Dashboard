Machine Learning Model Evaluation Dashboard

Project Overview

This project builds an interactive evaluation dashboard for comparing machine learning classification models using a real-world Breast Cancer Wisconsin Diagnostic dataset.

Objectives

- Analyze a real-world dataset.
- Handle class imbalance.
- Train at least two classification models.
- Evaluate model performance.
- Visualize results through an interactive dashboard.
- Create model cards for both classifiers.

Dataset

- Name: Breast Cancer Wisconsin Diagnostic
- Total Records: 569
- Features: 30
- Classes: Malignant and Benign
- Training Samples: 455
- Testing Samples: 114

The dataset is loaded using Scikit-learn.

Models Used

1. Logistic Regression
2. Random Forest

Technologies and Libraries

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Plotly

Class Imbalance Handling

Both models use "class_weight='balanced'".

Logistic Regression uses StandardScaler for feature scaling.

Evaluation Metrics

- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

Model Performance

Metric| Logistic Regression| Random Forest
Precision| 0.9855| 0.9583
Recall| 0.9444| 0.9583
F1-Score| 0.9645| 0.9583
ROC-AUC| 0.9954| 0.9942

Interactive Dashboard

The dashboard contains:

- Logistic Regression Confusion Matrix
- Random Forest Confusion Matrix
- ROC Curve Comparison for Malignant Class
- Model Metrics Comparison

Model Cards

Separate model cards are created for Logistic Regression and Random Forest, including model details, metrics, confusion matrices, and limitations.

Preferred Model

Logistic Regression is selected based on its higher F1-Score, ROC-AUC, and malignant class recall.

Conclusion

Both models achieved strong results. Logistic Regression performed slightly better on the selected overall metrics and detected more malignant cases in the test set.

Limitations

- Evaluation uses one train-test split.
- Dataset has moderate class imbalance.
- Results are for educational purposes only.
- This project is not intended for medical diagnosis.

How to Run

1. Download the notebook.
2. Open Google Colab.
3. Upload the ".ipynb" notebook.
4. Run the cells in order.

Project File

"Model_Evaluation_Dashboard.ipynb"

---

Created as a machine learning model evaluation assignment.
