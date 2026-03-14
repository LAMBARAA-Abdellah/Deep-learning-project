# Deep Learning Project: House Prices Prediction

Professional implementation of a Deep Learning pipeline for real estate price prediction using Artificial Neural Networks (ANN).

## 📌 Project Overview
This repository contains a complete Deep Learning Work (TP) focused on predicting house sale prices using the Ames, Iowa dataset. It covers everything from dataset preparation and feature engineering to the implementation and evaluation of a deep neural network compared to a traditional Lasso regression baseline.

## 🚀 Key Features
- **Exploratory Data Analysis (EDA)**: Thorough analysis of features and target variable distribution.
- **Advanced Preprocessing**:
  - Imputation of missing values.
  - Log-transformation for target normalization.
  - Monotonic & Label encoding for categorical variables.
  - Feature scaling using `MinMaxScaler`.
- **Feature Selection**: Automated selection using Lasso ($L1$ regularization).
- **Deep Learning Model**: 
  - Sequential ANN built with Keras/TensorFlow.
  - Optimized architecture with Dropout and Early Stopping to prevent overfitting.
  - Comparison with baseline metrics (MSE, RMSE, R2).

## 📊 Results Summary
The ANN model successfully captured non-linear relationships, outperforming the Lasso baseline:

| Model | RMSE | R2 Score |
| :--- | :--- | :--- |
| **ANN (Our Model)** | **30,742** | **0.865** |
| Lasso Baseline | 32,818 | 0.843 |

## 📂 Project Structure
- `main.tex`: Final technical report (LaTeX).
- `01-model-training.ipynb`, etc.: Jupyter notebooks documenting the pipeline.
- `xtrain.csv`, `ytrain.csv`: Processed datasets.

## 🛠️ Requirements
- Python 3.x
- TensorFlow / Keras
- Scikit-learn
- Pandas, NumPy
- Matplotlib, Seaborn

## 👤 Author
**Abdellah LAMBARAA**  
Master BDCC - ENSET
