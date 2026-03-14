# Logistic Regression From Scratch

![Python](https://img.shields.io/badge/Python-3.10-blue)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-orange)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Logistic%20Regression-green)
![Status](https://img.shields.io/badge/Project-Complete-brightgreen)

A complete implementation of **Logistic Regression from scratch using NumPy**.  
This project demonstrates the **mathematical foundation of logistic regression and gradient descent optimization** applied to a real-world medical dataset.

The goal is to understand how logistic regression works internally by implementing every step of the algorithm manually instead of using machine learning libraries.

---

# Project Objective

The purpose of this project is to:

• Understand the mathematical foundations of logistic regression  
• Implement gradient descent optimization manually  
• Build a binary classification model from scratch  
• Apply the model to a real-world dataset  
• Evaluate model performance  

This project focuses on **learning machine learning fundamentals deeply** rather than relying on pre-built libraries.

---

# Dataset

Dataset used: **Breast Cancer Wisconsin Dataset**

This dataset contains measurements of tumor characteristics that help determine whether a tumor is **malignant (cancerous)** or **benign (non-cancerous)**.

### Features

Some of the features include:

- radius
- texture
- perimeter
- area
- smoothness
- concavity
- symmetry

### Target Variable

Original labels:

| Label | Meaning |
|------|--------|
M | Malignant |
B | Benign |

After preprocessing:

| Value | Meaning |
|------|--------|
1 | Malignant |
0 | Benign |

### Dataset Statistics

| Property | Value |
|--------|-------|
Samples | 569 |
Features | 30 |
Target | Diagnosis |

---

# Machine Learning Pipeline

This project follows a full machine learning workflow:

1. Data Loading  
2. Data Cleaning  
3. Feature Scaling  
4. Train/Test Split  
5. Logistic Regression Implementation  
6. Gradient Descent Optimization  
7. Model Training  
8. Model Evaluation  
9. Training Loss Visualization  

---

# Logistic Regression Model

Logistic regression predicts the probability that an input belongs to a particular class.

The model first computes a **linear combination of input features**:

z = w · x + b

Where:

- **w** = weight vector  
- **x** = feature vector  
- **b** = bias term  

The linear output is passed through the **sigmoid function** to produce a probability.

### Sigmoid Function

σ(z) = 1 / (1 + e^(-z))

This ensures the output lies between **0 and 1**.

---

# Decision Rule

The predicted probability is converted into a class label:

If:

p ≥ 0.5 → Malignant (1)

p < 0.5 → Benign (0)

---

# Loss Function

The model is trained using the **Binary Cross Entropy Loss**.

Loss function:

L = -(1/n) Σ [ y log(p) + (1 - y) log(1 - p) ]

Where:

- **y** = true label  
- **p** = predicted probability  
- **n** = number of samples  

The objective of training is to **minimize this loss function**.

---

# Gradient Descent Optimization

The model parameters are optimized using **Gradient Descent**.

Parameter updates:

w = w - α * dw

b = b - α * db

Where:

- **α** = learning rate  
- **dw** = gradient of loss w.r.t weights  
- **db** = gradient of loss w.r.t bias  

Gradients are computed as:

dw = (1/n) Xᵀ (p - y)

db = (1/n) Σ (p - y)

---

# Model Implementation

The algorithm is implemented manually using:

- **NumPy** for numerical computation
- **Gradient Descent** for optimization
- **Sigmoid activation** for probability prediction

Main components implemented:

• Sigmoid function  
• Logistic Regression class  
• Gradient descent training loop  
• Prediction function  

This provides a deeper understanding of how machine learning algorithms work internally.

---

# Model Performance

After training the model for **1000 iterations**, the model achieved:

Accuracy ≈ **99.12%**

on the test dataset.

This indicates that logistic regression effectively captures the relationship between tumor measurements and cancer diagnosis.

---

# Training Loss Curve

The training loss curve shows how the model error decreases during training.

As gradient descent updates the model parameters, the loss gradually decreases, indicating that the model is learning.

![Training Loss](images/loss_curve.png)

---

# Results Summary

| Metric | Value |
|------|------|
Accuracy | **99.12%** |
Iterations | 1000 |
Learning Rate | 0.01 |
Dataset | Breast Cancer Wisconsin |

---

# Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook

---

# Project Structure

```
Logistic-Regression-From-Scratch
│
├── data
│   └── breast_cancer.csv
│
├── notebooks
│   └── logistic_regression_from_scratch.ipynb
│
├── images
│   └── loss_curve.png
│
└── README.md
```

---

# Key Learnings

This project helped develop a deeper understanding of:

- Logistic Regression mathematics
- Binary classification models
- Gradient descent optimization
- Feature scaling importance
- Building machine learning algorithms from scratch

Implementing algorithms manually provides a strong foundation for understanding advanced machine learning techniques.

---

# Future Improvements

Possible improvements include:

• Comparing results with **sklearn Logistic Regression**  
• Adding **L1 / L2 regularization**  
• Implementing **Stochastic Gradient Descent**  
• Visualizing **decision boundaries**  
• Extending to **multiclass classification**

---

# Conclusion

This project demonstrates how Logistic Regression works internally by implementing the algorithm from scratch.

Building machine learning models manually provides deeper insight into:

- optimization
- probability modeling
- gradient descent
- numerical computation

Understanding these foundations is essential for mastering machine learning.