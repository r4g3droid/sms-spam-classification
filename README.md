# SMS Spam Classification

## Project Overview

This project uses the **UCI SMS Spam Collection dataset** to classify SMS messages as either spam or ham (legitimate messages).

The primary objective is to compare the performance of two machine learning classification algorithms, **Multinomial Naive Bayes** and **Logistic Regression**, and determine how effectively each model identifies spam messages.

## Project Workflow

1. **Exploratory Data Analysis (EDA):** Explore the dataset, examine label distributions, and perform data cleaning.
2. **Data Preprocessing:** Separate the features and target labels, encode the ham/spam labels, and prepare the data for classification.
3. **Train-Test Split:** Divide the dataset into training and testing sets to evaluate model performance on unseen data.
4. **Text Vectorization:** Apply `CountVectorizer` to convert SMS messages into numerical word-count representations.
5. **Model Training:** Train two classification models using the same training data:
   - Multinomial Naive Bayes
   - Logistic Regression
6. **Model Evaluation:** Evaluate and compare both models using classification metrics and confusion matrices.

## Evaluation Metrics

The following metrics and evaluation tools are used:

- **Accuracy Score:** Measures the overall proportion of correctly classified messages.
- **Precision Score:** Measures how many messages predicted as spam were actually spam.
- **Recall Score:** Measures how many actual spam messages were correctly identified.
- **F1 Score:** Balances precision and recall.
- **Confusion Matrix:** Examines true positives, true negatives, false positives, and false negatives.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Dataset

**Source:** [UCI Machine Learning Repository - SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection)

The dataset contains SMS messages labeled as either ham or spam and is used as the basis for training and evaluating both classification models.

## Project Goal

Compare Multinomial Naive Bayes and Logistic Regression using the same dataset, preprocessing approach, and train-test split to determine which model performs better for SMS spam classification.
