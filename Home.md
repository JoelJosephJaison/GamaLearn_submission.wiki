# Welcome to the GamaLearn_submission wiki!

## Machine Learning Classification Project
### Objective
The aim of this project is to apply various machine learning models to the given dataset and classify the target variable. The objective is to evaluate and compare the performance of different machine learning algorithms and determine the best model for classifying the data based on accuracy and other performance metrics.

## Models Used
- **Support Vector Machine (SVM)**
- **K-Nearest Neighbors (KNN)**
- **Random Forest**
- **Logistic Regression**
- **Naive Bayes**

## Technologies
- **Programming Language**: Python
- **Libraries**: 
  - Pandas
  - Scikit-learn
  - Seaborn
  - Matplotlib
- **Environment**: Jupyter Notebook

## Dataset
The dataset used in this project contains health-related features such as age, sex, cholesterol levels, and other medical indicators. The target variable indicates the presence or absence of heart disease.

## Data Processing Steps
1. **Loading the Dataset**: The dataset is loaded using Pandas.
2. **Data Cleaning**: Missing values are handled, and duplicate entries are removed.
3. **Data Exploration**: Basic statistics and visualizations are generated to understand the data distribution.
4. **Feature Engineering**: Categorical features are converted to appropriate data types.

## Model Training and Evaluation
- The dataset is split into training and testing sets.
- Each model is trained on the training set and evaluated on the testing set.
- Metrics such as accuracy, precision, recall, and F1-score are calculated for comparison.

## Results
| Model               | Accuracy | Precision | Recall | F1-score |
|---------------------|----------|-----------|--------|----------|
| SVM                 | 0.7434   | 0.74      | 0.74   | 0.74     |
| KNN                 | 0.9977   | 1.00      | 1.00   | 1.00     |
| Random Forest       | 1.0000   | 1.00      | 1.00   | 1.00     |
| Logistic Regression | 0.8596   | 0.86      | 0.86   | 0.86     |
| Naïve Bayes         | 0.8319   | 0.83      | 0.83   | 0.83     |

## Conclusion
The KNN and Random Forest models achieved perfect accuracy, indicating potential overfitting. Logistic Regression and Naive Bayes provided consistent results, while SVM underperformed and may benefit from parameter tuning.
