## Dataset Overview

The SMS Spam Collection dataset was used for this classification task.

After data cleaning and duplicate removal, the final dataset contained 5,132 messages across two columns: `label` and `message`.

The class distribution was:

| Label | Number of Messages | Percentage |
|---|---:|---:|
| Ham | 4,500 | 87.69% |
| Spam | 632 | 12.31% |
| **Total** | **5,132** | **100%** |

The dataset contained no missing values after cleaning. 
The data was divided into training and testing sets using an 80:20 split, with stratification to preserve the class distribution.


## Model Performance Comparison

The following table compares the performance of Multinomial Naive Bayes and Logistic Regression across five evaluation metrics.

| Evaluation Metric | Multinomial Naive Bayes | Logistic Regression |
|---|---:|---:|
| Training Accuracy | 99.12% | 99.66% |
| Testing Accuracy | 98.15% | 97.47% |
| Precision | 95.73% | 94.64% |
| Recall | 88.89% | 84.13% |
| F1-score | 92.18% | 89.08% |

### Key Observations

- Multinomial Naive Bayes achieved better performance across all four testing metrics.
- Naive Bayes achieved higher recall, identifying a greater proportion of actual spam messages.
- Logistic Regression achieved higher training accuracy, but this did not translate into better testing performance.
- Naive Bayes had a smaller training-testing accuracy gap, suggesting more consistent performance between the two datasets.

Overall, Multinomial Naive Bayes performed better than Logistic Regression on this dataset and train-test split.

![Overall Model Performance](model_performance_comparison.png)

## Confusion Matrix Comparison

The following heatmaps compare the classification performance of Multinomial Naive Bayes and Logistic Regression.

![Confusion Matrix Comparison](confusion_matrix_comparison.png)

## Classification Error Comparison

The following table compares the two models based on their incorrect predictions.

| Model | False Positives | False Negatives |
|---|---:|---:|
| Multinomial Naive Bayes | 5 | 14 |
| Logistic Regression | 6 | 20 |

### Observations

- Multinomial Naive Bayes produced fewer false positives and false negatives.
- Logistic Regression missed 20 actual spam messages, compared to 14 for Naive Bayes.
- Both models had more false negatives than false positives, indicating that identifying conversational or less obvious spam messages was a challenge.

![Classification Error Comparison](classification_error_comparison.png)

## Error Analysis

Further analysis was performed on the misclassified messages, particularly the false negatives produced by Multinomial Naive Bayes.

### Observations

- Naive Bayes incorrectly classified 14 actual spam messages as ham.
- Some of these messages contained conversational and personal language, making them resemble legitimate SMS messages.
- Comparing the most frequent words in correctly classified spam messages (112 true positives) with the misclassified spam messages (14 false negatives) revealed differences in their vocabulary.
- Some words in the false negatives were less common among the correctly classified spam messages.

This suggests that the vocabulary patterns learned during training may have contributed to the misclassification of conversational spam. However, this was an observation rather than a proven cause.

The analysis highlighted a limitation of the Bag-of-Words approach: individual word frequencies do not capture the full context or intent of a message.



## Final Conclusion

This project explored SMS spam classification using two supervised machine learning algorithms: Multinomial Naive Bayes and Logistic Regression.

Both models achieved strong classification performance, with testing accuracies above 97%.

However, Multinomial Naive Bayes outperformed Logistic Regression across all four testing evaluation metrics:

- Testing Accuracy: 98.15%
- Precision: 95.73%
- Recall: 88.89%
- F1-score: 92.18%

Naive Bayes also produced fewer false positives and false negatives compared to Logistic Regression.

The results suggest that Multinomial Naive Bayes was the better-performing model for this particular dataset and train-test split.

Through error analysis, it was also observed that conversational spam messages could be difficult to distinguish from legitimate messages using word-frequency features alone.

Overall, this project provided practical experience with data cleaning, exploratory analysis, text preprocessing, feature extraction using CountVectorizer, supervised model training, evaluation metrics, and model comparison.

It also highlighted the importance of looking beyond accuracy when evaluating classification models, particularly when working with imbalanced datasets.
