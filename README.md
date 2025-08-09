

In recent years, machine learning has become a vital tool for solving classification problems across various domains, from healthcare to finance.
This project focuses on applying **Logistic Regression** to the **Iris flower dataset** — a well-known benchmark in pattern recognition and statistics

1. Introduction

The goal of this project is to classify iris flowers into one of three species (*Setosa, Versicolor, Virginica*) based on four features
* Sepal length
* Sepal width
* Petal length
* Petal width

Logistic Regression, a simple yet effective linear classifier, was chosen for this task.

---

### **2. Dataset Description**

The dataset is the **Iris dataset** from `scikit-learn`, which contains:

* **Samples:** 150 flower measurements
* **Features:** 4 numeric features
* **Classes:** 3 species, each with 50 samples

**Sample Data:**

| Sepal Length | Sepal Width | Petal Length | Petal Width | Target    |
| ------------ | ----------- | ------------ | ----------- | --------- |
| 5.1          | 3.5         | 1.4          | 0.2         | Setosa    |
| 6.2          | 3.4         | 5.4          | 2.3         | Virginica |

---

3. Methodology**

1. Data Splitting:** The dataset was split into training (80%) and testing (20%) subsets.
2. Model Selection:** Logistic Regression with `max_iter=200`.
3. Training:** The model was trained using the training subset.
4. Evaluation:** Accuracy, classification report, and confusion matrix were computed on the test subset.

---

4. Results

**Accuracy:** `95%`

**Classification Report:


              precision    recall  f1-score   support

      setosa       1.00      1.00      1.00        10
  versicolor       1.00      0.90      0.95        10
   virginica       0.91      1.00      0.95        10

    accuracy                           0.97        30
   macro avg       0.97      0.97      0.97        30
weighted avg       0.97      0.97      0.97        30
```

Confusion Matrix:

| Actual / Predicted | Setosa | Versicolor | Virginica |
| ------------------ | ------ | ---------- | --------- |
| **Setosa**         | 10     | 0          | 0         |
| **Versicolor**     | 0      | 9          | 1         |
| **Virginica**      | 0      | 0          | 10        

5. Discussion

The model performed exceptionally well with 97% accuracy. All Setosa flowers were classified correctly, while there was minimal misclassification between Versicolor and Virginica.
Feature importance analysis shows that petal length and petal width are the most influential features for classificatio

6. Conclusion

Logistic Regression is highly effective for this dataset, achieving near-perfect classification. This confirms that the Iris dataset is well-suited for basic machine learning algorithms and is a strong example for beginners.

7. Future Work

* Try more advanced models such as Random Forest or SVM.
* Implement cross-validation for more robust accuracy estimation.
* Expand the dataset to include noisy or real-world flower measurements.


