
# 🌸 Iris Flower Classifier

This project uses the classic Iris dataset to build a simple machine learning model that predicts the species of an iris flower based on its sepal and petal measurements.

## 📂 Project Overview

- **Model Used**: Logistic Regression  
- **Accuracy**: 96.67%  
- **Dataset**: Scikit-learn’s built-in Iris dataset (150 samples, 3 classes)

The goal is to demonstrate a clean, beginner-friendly ML pipeline:
1. Data loading
2. Preprocessing
3. Model training
4. Evaluation
5. Visualization

## 📊 Features

- Sepal length (cm)  
- Sepal width (cm)  
- Petal length (cm)  
- Petal width (cm)

## 🛠️ Tools & Libraries

- Python 3.11
- Pandas
- NumPy
- Seaborn
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## 📈 Results

- Confusion matrix shows clear classification
- Most Setosa, Versicolor, and Virginica flowers correctly classified
- Pairplot shows strong class separability, especially in petal features

## 📸 Visuals

Include these if you’ve saved plots:

- Pairplot of feature distributions
- Confusion matrix heatmap

## 🧠 Learnings

- Applied logistic regression on a clean dataset
- Practiced full ML pipeline from loading to evaluation
- Used visualization to understand feature importance

## 🚀 How to Run

1. Clone this repo  
2. Install dependencies from `requirements.txt`  
3. Open `iris_flower_classifier.ipynb`  
4. Run all cells

```bash
pip install -r requirements.txt
jupyter lab
