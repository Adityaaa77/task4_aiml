Task 4: Classification with Logistic Regression Objective : -



Build a binary classifier using Logistic Regression on the Breast Cancer Wisconsin Dataset and evaluate it using standard classification metrics.



Dataset : - Dataset used: Breast Cancer Wisconsin Dataset (binary classification: malignant vs. benign). Features: 30 numeric features representing tumor characteristics.



Target: 0 = Malignant 1 = Benign



Steps Performed : - Imported Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn. Loaded Dataset: Breast Cancer dataset from sklearn.datasets. Train/Test Split: 80% training, 20% testing. Feature Standardization: StandardScaler applied to normalize features. Model Training: Logistic Regression fitted on training data. Model Evaluation: Confusion Matrix Precision, Recall, Accuracy ROC-AUC Score



Classification Report : - Threshold Tuning: Adjusted classification threshold to analyze effect on precision and recall. Sigmoid Function Explained: Visualized the sigmoid curve to show probability mapping between 0 and 1.



Results : - Confusion Matrix showing classification performance in terms of True Positives, True Negatives, False Positives, and False Negatives. Precision and Recall analysis and trade-off discussion. ROC-AUC score indicating overall model performance. Threshold effect: lowering threshold increased recall but decreased precision.



Visualizations : - Sigmoid function curve. ROC curve. Confusion matrix heatmap.

