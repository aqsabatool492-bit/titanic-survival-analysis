# 🚢 Titanic Survival Analysis

### Exploratory Data Analysis & Machine Learning Classification

An end-to-end Data Science project combining exploratory data analysis (EDA), data preprocessing, visualization, and multiple machine learning and deep learning classification techniques to analyze and predict Titanic passenger survival.

## 📌 Project Overview

This project explores passenger characteristics and survival patterns in the Titanic dataset and develops classification models to predict whether passengers survived.

It implements three different classification approaches:

- Gaussian Naive Bayes
- K-Nearest Neighbors (KNN)
- Convolutional Neural Network (CNN)

## 🎯 Objectives

- Explore and understand the dataset.
- Identify missing values and examine data quality.
- Analyze survival patterns through visualizations.
- Preprocess numerical and categorical features.
- Implement multiple classification algorithms.
- Compare machine learning and deep learning approaches.
- Evaluate model performance using classification metrics.

## 🛠️ Technologies & Libraries

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- TensorFlow and Keras
- Jupyter Notebook
- Google Colab

## 📂 Dataset

The dataset contains **891 passenger records and 12 columns**.

The target variable is `Survived`:

- `0` — Did not survive
- `1` — Survived

Selected features include passenger class, sex, age, family relationships, fare, and embarkation port.

## 🔍 Exploratory Data Analysis

The analysis includes:

- Dataset structure and statistical summaries
- Missing-value and duplicate analysis
- Survival distribution
- Survival comparisons by sex and passenger class
- Age and fare distributions
- Embarkation analysis
- Correlation analysis

## ⚙️ Data Preprocessing

- Selected relevant input features and the target variable.
- Excluded passenger identifiers, names, ticket numbers, and cabin information.
- Imputed missing numerical values using the median.
- Imputed missing categorical values using the most frequent category.
- Scaled numerical features.
- Encoded categorical features using one-hot encoding.
- Split the data into training and testing sets using an 80:20 stratified split.

## 🤖 Machine Learning & Deep Learning Models

### 1. Gaussian Naive Bayes

A probabilistic classification algorithm based on Bayes' theorem, used to predict passenger survival from selected passenger attributes.

### 2. K-Nearest Neighbors (KNN)

A supervised machine learning algorithm that classifies passengers based on the similarity of their features to neighboring training samples.

The implementation includes feature preprocessing, model training, prediction, and performance evaluation.

### 3. Convolutional Neural Network (CNN)

A deep learning approach implemented using a **1D Convolutional Neural Network (Conv1D)** adapted for the Titanic tabular dataset.

The architecture includes:

- Conv1D layers for feature pattern extraction
- MaxPooling1D for dimensionality reduction
- Flatten layer
- Dense layers for classification
- Dropout for reducing overfitting
- Sigmoid activation for binary survival prediction

The model was implemented using TensorFlow and Keras, with training and validation accuracy and loss visualizations.

## 📊 Model Performance

### Gaussian Naive Bayes

Evaluation on 179 test samples:

| Metric | Score |
|---|---:|
| Accuracy | 78.77% |
| ROC-AUC | 0.8191 |
| Precision — Did Not Survive | 0.82 |
| Recall — Did Not Survive | 0.85 |
| F1-Score — Did Not Survive | 0.83 |
| Precision — Survived | 0.74 |
| Recall — Survived | 0.70 |
| F1-Score — Survived | 0.72 |

**Confusion Matrix**

| Actual / Predicted | Did Not Survive | Survived |
|---|---:|---:|
| Did Not Survive | 93 | 17 |
| Survived | 21 | 48 |

The model correctly classified **141 of 179 passengers**, achieving 78.77% accuracy.

### K-Nearest Neighbors (KNN)

Evaluation results:

| Metric | Score |
|---|---:|
| Accuracy | 81.56% |

**Confusion Matrix**

| Actual / Predicted | Did Not Survive | Survived |
|---|---:|---:|
| Did Not Survive | 98 | 12 |
| Survived | 21 | 48 |

The KNN model achieved 81.56% accuracy on the test dataset.

### Convolutional Neural Network (CNN)

The CNN model was trained and evaluated using TensorFlow and Keras.

Evaluation includes:

- Test accuracy and loss
- Confusion matrix
- Classification report
- Training and validation accuracy graphs
- Training and validation loss graphs
- Sample passenger survival prediction

## 📈 Key Learnings

- Exploratory data analysis and data visualization
- Missing-value handling and feature preprocessing
- Numerical and categorical data transformation
- Binary classification using Gaussian Naive Bayes
- Distance-based classification using KNN
- Deep learning and 1D convolutional neural networks
- Model evaluation using accuracy, precision, recall, F1-score, and ROC-AUC
- Training and validation performance analysis
- Building machine learning and deep learning workflows

## 🔮 Future Improvements

- Compare the performance of all implemented models.
- Apply cross-validation and hyperparameter tuning.
- Explore additional feature engineering techniques.
- Experiment with other machine learning and deep learning architectures.
- Investigate model limitations and classification thresholds.

## 👩‍💻 Author

**Aqsa Batool**  
Computer Science Student | Aspiring Data Scientist

---

*Developed as an educational project to practice exploratory data analysis, machine learning, and deep learning classification techniques.*
