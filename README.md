# Support Vector Machine (SVM) Binary Classification Project

This repository contains Python code demonstrating a complete workflow for **binary classification** using **Support Vector Machines (SVMs)** in scikit-learn. It covers data preparation, model training with different kernels, visualization of decision boundaries, and optimal hyperparameter tuning using cross-validation.

---

## 🚀 Project Overview

The primary goal of this project is to compare the performance and decision surfaces of two major SVM kernel types: **Linear** and **Radial Basis Function (RBF)**, and to find the best performing model through a comprehensive tuning process.

### 🎯 Key Steps Covered

1.  **Data Loading & Preparation:** The scikit-learn's **Iris Dataset** is used, reduced to two features and two classes for the binary classification task. Features are standardized using `StandardScaler`.
2.  **Model Training:** Training of `SVC` models with `kernel='linear'` and `kernel='rbf'`.
3.  **Visualization:** Decision boundaries for both the linear and RBF models are plotted in 2D to visually understand how each kernel separates the data.
4.  **Hyperparameter Tuning:** A **Grid Search with 5-fold Cross-Validation** (`GridSearchCV`) is performed to optimize the key hyperparameters **C** (regularization) and **gamma** (kernel coefficient).
5.  **Performance Evaluation:** The final, best-tuned model is evaluated using **10-fold cross-validation** to provide a robust performance estimate.

---

## 🛠️ Requirements

The code is written in Python and requires the following libraries:

* `numpy`
* `matplotlib`
* `scikit-learn`
