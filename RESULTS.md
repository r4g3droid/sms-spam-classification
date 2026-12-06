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

### Overall Model Performance

![Overall Model Performance Comparison](model_performance_comparison.png)



Confusion Matrix Comparison



Classification Error Comparison



Error Analysis



Final Conclusion
