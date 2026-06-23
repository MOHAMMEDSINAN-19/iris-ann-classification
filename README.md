# iris-ann-classification
Artificial Neural Network (ANN) based Iris flower classification project using TensorFlow/Keras. The model classifies Iris flowers into Setosa, Versicolor, and Virginica with data preprocessing, feature scaling, model training, evaluation, and prediction.

# 🌸 Iris ANN Classification

## 📌 Project Overview

This project implements an Artificial Neural Network (ANN) using TensorFlow/Keras to classify Iris flowers into three species:

- Iris Setosa
- Iris Versicolor
- Iris Virginica

The model is trained on the famous Iris dataset and demonstrates the complete deep learning workflow, including data preprocessing, feature scaling, model building, training, evaluation, and prediction.

---

## 🎯 Objectives

- Load and preprocess the Iris dataset.
- Perform feature scaling for better model performance.
- Build an Artificial Neural Network (ANN) using TensorFlow/Keras.
- Train and evaluate the model.
- Predict flower species using unseen data.
- Save the trained model and scaler for future use.

---

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- Scikit-Learn
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## 📂 Dataset

The project uses the Iris dataset available in Scikit-Learn.

Features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Target Classes:

- Setosa
- Versicolor
- Virginica

---

## ⚙️ Project Workflow

### 1. Data Loading
- Load Iris dataset from Scikit-Learn.

### 2. Data Preprocessing
- Create DataFrame
- Check missing values
- Encode target labels
- Split data into training and testing sets

### 3. Feature Scaling
- Standardize features using StandardScaler.

### 4. ANN Model Building
- Input Layer
- Hidden Layers with ReLU activation
- Output Layer with Softmax activation

### 5. Model Training
- Train the ANN using training data.
- Monitor loss and accuracy.

### 6. Model Evaluation
- Evaluate model performance on test data.
- Generate accuracy metrics.

### 7. Prediction
- Predict species for unseen flower samples.

### 8. Model Saving
- Save trained ANN model.
- Save scaler for future predictions.

---

## 📊 Model Architecture

```text
Input Layer (4 Features)
        ↓
Dense Layer (16 Neurons, ReLU)
        ↓
Dense Layer (8 Neurons, ReLU)
        ↓
Output Layer (3 Neurons, Softmax)
```

---

## 📈 Results

The ANN model successfully classifies Iris flowers with high accuracy and demonstrates the effectiveness of deep learning for multiclass classification tasks.

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/iris-ann-classification.git
cd iris-ann-classification
```

Install required packages:

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

Run the Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
Iris ANN deep learning.ipynb
```

Execute all cells to train and test the model.

---

## 📋 Requirements

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
tensorflow
keras
joblib
```

---

## 🚀 Future Enhancements

- Hyperparameter tuning
- Cross-validation
- Model deployment using Flask/Streamlit
- Interactive prediction interface

---

## 👨‍💻 Author

Mohammed Sinan

Deep Learning Project using TensorFlow/Keras for Iris Flower Classification.
