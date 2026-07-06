Bank Marketing Term Deposit Subscription Prediction

Project Overview

This project predicts whether a bank customer will subscribe to a **term deposit** using machine learning techniques. The project uses the Bank Marketing dataset from the UCI Machine Learning Repository and compares the performance of two classification models: "Logistic Regression" and "Random Forest".

The project also applies SHAP (SHapley Additive Explanations) to interpret individual model predictions, making the model more transparent and explainable.

Objective

Develop a classification model to predict whether a customer will subscribe to a term deposit based on demographic information and previous marketing campaign data.

## Dataset
 Dataset: Bank Marketing Dataset
 Source: UCI Machine Learning Repository

The dataset contains "41,188 customer records" with "20 input features" and "1 target variable".

Target variable:

 "Yes" –> Customer subscribed to a term deposit.
 "No" –> Customer did not subscribe.

Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* SHAP
* Jupyter Notebook

##  Machine Learning Workflow

1. Data Loading
2. Data Exploration
3. Data Preprocessing
4. Feature Encoding
5. Train-Test Split
6. Logistic Regression Model
7. Random Forest Model
8. Model Evaluation
9. ROC Curve Analysis
10. SHAP Model Explainability

---

# Model Performance

| Model               | Accuracy | F1-Score | ROC-AUC |
| ------------------- | -------: | -------: | ------: |
| Logistic Regression |      92% |     0.54 |   0.942 |
| Random Forest       |      92% |     0.56 |   0.947 |

The Random Forest model achieved the best overall performance with a higher F1-score and ROC-AUC value.

---

##  Model Explainability

SHAP (SHapley Additive Explanations) was used to explain five individual predictions and visualize feature importance, providing insight into how different features influenced the model's decisions.

---

##  Project Structure

```text
Bank-Marketing-Term-Deposit-Prediction/
│
├── Bank_Marketing_Prediction.ipynb
├── bank-additional-full.csv
├── README.md
├── requirements.txt


##  How to Run

1. Clone the repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook
```

4. Run all notebook cells.

---

##  Results

* Successfully built and evaluated two classification models.
* Compared model performance using Confusion Matrix, F1-Score, and ROC-AUC.
* Applied SHAP to explain individual model predictions.
* Identified Random Forest as the best-performing model for this dataset.

---

##  Author

**Mir Abdul Baqi**

Computer Science Undergraduate

Interested in Machine Learning, Data Science, Artificial Intelligence, and Software Engineering.

