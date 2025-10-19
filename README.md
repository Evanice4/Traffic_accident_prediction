The objectives of this assignment are:

(1) to compare the performance of traditional ML models (Random Forest, Gradient Boosting, SVM, and Logistic Regression) against deep learning models (Simple NN, Deep NN with Batch Normalization, and a Functional API architecture) for traffic accident severity prediction.

(2) to evaluate their robustness in the presence of class imbalance, and 

(3) to examine the effect of dataset size on predictive performance.

**Dataset Description**

The dataset used was obtained from Kaggle’s Traffic Accident Prediction repository. It originally contained 840 samples with 14 features and one target variable indicating accident severity. After cleaning, 798 samples remained, distributed across three severity classes: Low (60%), Moderate (30%), and High (10%). The class imbalance reflects real-world accident severity distributions.
Features included categorical variables such as Weather, Road Type, and Time of Day, and numerical variables like Traffic Density, Speed Limit, Number of Vehicles, Driver Age, and Driver Experience; selected based on their relevance in prior literature.

**Data Preprocessing**

1. Missing values were imputed using median (numerical) and mode (categorical).

2. Categorical variables were label-encoded.

3. The target was encoded as 0 (Low), 1 (Moderate), 2 (High).

4. StandardScaler normalized features for SVM and logistic regression.

5. An 80/20 train-test split with stratification preserved class distribution.

**Model Architectures**


**Traditional ML:**

Random Forest (100 trees)
Gradient Boosting (default parameters)
SVM (RBF kernel)
Logistic Regression (max_iter=500)

**Deep Learning:**

Simple NN: 2 hidden layers (64, 32), dropout=0.3
Deep NN + BatchNorm: 2 hidden layers (128, 64), batch normalization, dropout=0.4
Functional API: feature extractor + classification head

Evaluation Metrics

Accuracy, precision, recall, F1-score, and ROC-AUC were used for comprehensive evaluation (Chicco & Jurman, 2020). Weighted averaging was applied to multiclass settings to mitigate imbalance effects.

**Evaluation Metrics**

Accuracy, precision, recall, F1-score, and ROC-AUC were used for comprehensive evaluation. Weighted averaging was applied to multiclass settings to mitigate imbalance effects.

Random Forest achieved the best average rank across five metrics, including the highest precision and F1-score. 

SVM and Logistic Regression also performed strongly in accuracy and recall. However, all models exhibited modest ROC/AUC scores, indicating limited discriminative ability between severity classes

**Practical Implications**

Prefer traditional ML for small, structured datasets.
Focus on feature engineering over architectural complexity.

 **Limitations**
 
Small dataset
Severe class imbalance
Limited feature engineering
Minimal hyperparameter tuning
Single dataset

 **Conclusion**
 
This assignment compared ML and DL models for traffic accident severity prediction. Random Forest achieved the best average performance across five metrics. Traditional ML approaches outperformed deep learning on small, imbalanced tabular data, supporting prior findings in the literature.

Dataset: https://www.kaggle.com/datasets/denkuznetz/traffic-accident-prediction 
