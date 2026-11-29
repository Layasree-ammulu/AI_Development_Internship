# Artificial Intelligence Internship – Project Documentation

## Overview

This document provides an overview of the three projects completed during my **Artificial Intelligence Internship at Alfido Tech**.

The projects cover customer churn prediction, handwritten digit classification, and deployment of a deep learning model using FastAPI and Docker.

---

## Task 1: Customer Churn Prediction Using Machine Learning

### Objective
To develop a supervised machine learning classification system that predicts whether a telecom customer is likely to churn.

### Machine Learning Models
- Logistic Regression
- Random Forest Classifier

### Dataset
Telco Customer Churn Dataset.

The dataset includes customer demographic information, service usage, contract details, and billing information.

### Data Preprocessing
- Converted `TotalCharges` into numeric format.
- Removed rows with missing values.
- Removed the customer ID column.
- Converted the target variable into numerical values.
- Standardized numerical features.
- Applied One-Hot Encoding to categorical features.

### Model Evaluation
The models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- 5-fold Stratified Cross-Validation

### Technologies Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn.

---

## Task 2: Handwritten Digit Classification Using CNN

### Objective
To build a Convolutional Neural Network (CNN) that recognizes handwritten digits from 0 to 9.

### Dataset
MNIST Handwritten Digit Dataset.

- 60,000 training images
- 10,000 testing images
- Image dimensions: 28 × 28 pixels
- Grayscale images
- 10 digit classes

### CNN Architecture
The model consists of:
- Input Layer
- Convolutional Layers
- Max Pooling Layers
- Flatten Layer
- Dense Layer
- Dropout Layer
- Output Layer with Softmax activation

### Image Preprocessing
- Normalized pixel values from 0–255 to 0–1.
- Added a channel dimension for CNN input.
- Prepared the training and testing data.

### Model Evaluation
The model was evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

### Prediction
A separate prediction program loads the saved CNN model and predicts a digit from a new handwritten image.

### Technologies Used
Python, TensorFlow, Keras, NumPy, Matplotlib, Seaborn, Scikit-learn, Pillow.

---

## Task 3: Model Deployment Using FastAPI and Docker

### Objective
To deploy a trained Dogs vs Cats CNN model as a REST API using FastAPI and containerize the application using Docker.

### Model
Trained Dogs vs Cats CNN model.

**Input Image Size:** 128 × 128 × 3

### Image Preprocessing
- Converted the uploaded image into RGB format.
- Resized the image to 128 × 128 pixels.
- Converted the image into a NumPy array.
- Normalized pixel values by dividing by 255.
- Prepared the image for model prediction.

### API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Check API status |
| GET | `/health` | Check API and model health |
| POST | `/predict` | Predict whether the image contains a dog or cat |

### API Testing
FastAPI Swagger UI was used to test the API by uploading images and checking prediction responses.

Swagger documentation:

`http://127.0.0.1:8000/docs`

### Docker
Docker was used to containerize the FastAPI application and its required dependencies.

Main Docker commands:

```bash
docker build -t dogs-cats-api .
```

```bash
docker run -d -p 8000:8000 --name dogs-cats-container dogs-cats-api
```

### Technologies Used
Python, TensorFlow, Keras, FastAPI, Uvicorn, NumPy, Pillow, Docker.

---

## Skills Gained

Through these projects, I gained practical experience in:

- Python programming for AI and machine learning.
- Data preprocessing and feature engineering.
- Supervised machine learning algorithms.
- Classification model evaluation.
- Convolutional Neural Networks.
- Image preprocessing and classification.
- Model saving and loading.
- REST API development using FastAPI.
- API testing using Swagger UI.
- Application containerization using Docker.

---

## Internship Details

| Detail | Information |
|---|---|
| Organization | Alfido Tech |
| Internship Domain | Artificial Intelligence |
| Internship Type | Virtual Internship |
| Projects Completed | 3 |

---
