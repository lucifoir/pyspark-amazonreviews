# Amazon Reviews Sentiment Classification (PySpark)
This project classifies Amazon product reviews as **positive** or **negative** using distributed text processing and machine learning pipelines in **Apache Spark**.

## Best Model
Random Forest — Accuracy: 90 %, F1-Score: 0.89

## Overview
Using PySpark’s MLlib, this notebook demonstrates:
- Scalable text preprocessing (cleaning, tokenization, stopword removal)
- TF–IDF feature extraction
- Model training and evaluation (Logistic Regression, Naive Bayes, Random Forest)
- Visualization of performance metrics and insights

## Frameworks
PySpark, Pandas, Seaborn, Matplotlib, Scikit-learn

## Dataset
[Amazon Reviews Dataset – Kaggle](https://www.kaggle.com/datasets/kritanjalijain/amazon-reviews)  
Includes product reviews labeled as **1 (negative)** and **2 (positive)**.

### Contents
- `2_PySpark_AmazonReviews.ipynb` — main notebook  
- `requirements.txt` — dependencies  
- `README.md` — project overview  
- `.gitignore` — ignored files for cleaner commits

## Results Summary
| Model | Accuracy | F1 Score | Precision | Recall |
|:--|:--:|:--:|:--:|:--:|
| Logistic Regression | 0.88 | 0.87 | 0.88 | 0.86 |
| Naive Bayes | 0.85 | 0.83 | 0.86 | 0.82 |
| Random Forest | 0.90 | 0.89 | 0.91 | 0.88 |

### Insights
- Random Forest performs best, balancing precision and recall.  
- Logistic Regression remains efficient and interpretable.  
- Review length correlates with sentiment intensity.

## Future Work
- Integrate **Word2Vec** or **BERT embeddings**  
- Apply **hyperparameter tuning** via Spark CrossValidator  
- Deploy as a **Spark Streaming** or REST-based service

---

© 2025 — Developed using PySpark and Python