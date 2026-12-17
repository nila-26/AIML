# Machine Learning – Concepts Learned

This document contains the Machine Learning concepts and algorithms I have learned through my daily study sessions.

## 1. Introduction to Machine Learning

Machine Learning is a branch of Artificial Intelligence that enables computers to learn patterns from data and make predictions or decisions without being explicitly programmed for every task.

### Types of Machine Learning

**1. Supervised Learning**
- Learns from labelled data.
- Uses input features and known output labels.
- Examples: Classification and Regression.

**2. Unsupervised Learning**
- Learns from unlabelled data.
- Identifies hidden patterns and groups in data.
- Example: Clustering.

**3. Reinforcement Learning**
- An agent learns by interacting with an environment.
- Uses rewards and penalties to improve its actions.

### Important Terms
- **Features:** Input variables used by a model.
- **Labels:** Target values that the model learns to predict.
- **Classification:** Predicting categories or classes.
- **Regression:** Predicting continuous numerical values.
- **Training Data:** Data used to train a model.
- **Testing Data:** Data used to evaluate a trained model.

## 2. Machine Learning Workflow

1. Collect the dataset.
2. Understand and explore the data.
3. Perform data preprocessing.
4. Split data into training and testing sets.
5. Select a suitable algorithm.
6. Train the model.
7. Make predictions.
8. Evaluate model performance.

## 3. Data Preprocessing

Data preprocessing prepares raw data before training a Machine Learning model.

### Missing Value Handling
- Mean Imputation: Replaces missing values with the mean.
- Median Imputation: Replaces missing values with the median.
- Mode Imputation: Replaces missing values with the most frequent value.

### Encoding
Converts categorical data into numerical representations.

- Label Encoding
- One-Hot Encoding

### Feature Scaling
Brings numerical features to comparable scales.

- Standardization
- Normalization

### Other Techniques
- Train-Test Split
- SMOTE: Handles class imbalance by generating synthetic minority-class samples.

## 4. Decision Tree

A Decision Tree is a supervised Machine Learning algorithm used for classification and regression.

It makes decisions by splitting data based on feature values.

### Important Concepts
- Root Node: The starting point of the tree.
- Decision Node: A point where data is split.
- Leaf Node: The final prediction.
- Gini Impurity: Measures how mixed the classes are.
- Entropy: Measures the impurity or uncertainty in the data.
- Information Gain: Measures the reduction in entropy after a split.

A pure node contains data belonging to only one class.

## 5. K-Nearest Neighbors (KNN)

KNN is a supervised Machine Learning algorithm used for classification and regression.

It predicts the output of a new data point based on its nearest neighbouring data points.

### Working
1. Choose the value of K.
2. Calculate distances between the new point and existing data points.
3. Find the K nearest neighbours.
4. For classification, use majority voting to determine the predicted class.

### Important Concepts
- K: Number of nearest neighbours.
- Euclidean Distance: Measures the distance between data points.
- Feature Scaling: Important because KNN depends on distance calculations.

## 6. Logistic Regression

Logistic Regression is a supervised Machine Learning algorithm mainly used for classification.

It predicts the probability that a data point belongs to a particular class.

### Important Concepts
- Uses the Sigmoid Function to convert outputs into probabilities between 0 and 1.
- Uses a decision threshold, commonly 0.5, to determine the predicted class.
- `predict_proba()` returns class probabilities.
- `predict()` returns the predicted class.

Example:
- Probability of Not Spam = 0.80
- Probability of Spam = 0.20

Prediction: Not Spam.

## 7. Random Forest

Random Forest is a supervised Machine Learning algorithm that combines multiple Decision Trees to make predictions.

### Working
1. Creates multiple Decision Trees.
2. Each tree makes its own prediction.
3. Combines the predictions.
4. Uses majority voting for classification.

### Important Concepts
- Ensemble Learning: Combining multiple models.
- `n_estimators`: Number of trees in the forest.
- Majority Voting: Selects the most frequently predicted class.
- Feature Importance: Indicates how useful features were to the trained forest.

Random Forest generally provides more stable predictions than relying on a single Decision Tree.

## 8. Support Vector Machine (SVM)

SVM is a supervised Machine Learning algorithm used for classification and regression.

It tries to find the best decision boundary, called a hyperplane, to separate different classes.

### Important Concepts
- Hyperplane: Decision boundary that separates classes.
- Margin: Distance between the hyperplane and the nearest data points.
- Support Vectors: Data points closest to the decision boundary.
- Kernel: Helps SVM handle different types of decision boundaries.

### Types of Kernels
- Linear Kernel
- Polynomial Kernel
- RBF Kernel

### C Parameter
- Small C: Allows more classification errors and gives stronger regularization.
- Large C: Penalizes classification errors more strongly.

## 9. K-Means Clustering

K-Means is an unsupervised Machine Learning algorithm used to group similar data points into clusters.

It discovers groups in data without requiring predefined labels.

### Important Concepts
- K: Number of clusters.
- Centroid: Centre point of a cluster.
- Clustering: Grouping similar data points.
- Distance Calculation: Finds the nearest centroid.
- Convergence: The point at which centroid positions stop changing significantly.

### Working of K-Means
1. Choose the number of clusters (K).
2. Initialize K centroids.
3. Assign each data point to its nearest centroid.
4. Update the centroid positions.
5. Repeat the assignment and update steps until the clusters become stable.

Example: Grouping customers based on their spending habits.

## 10. Model Evaluation

Model evaluation helps measure how well a Machine Learning model performs.

### Important Metrics

- **Accuracy:** Percentage of correctly predicted observations.
- **Confusion Matrix:** Shows correct and incorrect predictions for each class.
- **Precision:** Measures how many predicted positive cases were actually positive.
- **Recall:** Measures how many actual positive cases were correctly identified.
- **F1-Score:** Harmonic mean of precision and recall.

## 11. Algorithms Summary

| Algorithm | Learning Type | Main Purpose |
|---|---|---|
| Decision Tree | Supervised | Classification and Regression |
| KNN | Supervised | Classification and Regression |
| Logistic Regression | Supervised | Classification |
| Random Forest | Supervised | Classification and Regression |
| SVM | Supervised | Classification and Regression |
| K-Means | Unsupervised | Clustering |

## 12. Current Learning Progress

- Learned the fundamental concepts of Machine Learning.
- Studied data preprocessing techniques.
- Understood five supervised learning algorithms.
- Learned the fundamentals of K-Means clustering.
- Studied important model evaluation metrics.
- Practiced Machine Learning concepts using datasets.

**Next Goal:** Implement the learned algorithms through practical exercises and real-world datasets.

---
*Learning Machine Learning one concept at a time.*
