# Skin Disease Classification using CNN

## Project Overview

This project focuses on developing a Deep Learning-based Skin Disease Classification system using Convolutional Neural Networks (CNN). The model is trained on the HAM10000 dataset to automatically identify and classify skin diseases from dermoscopic images.

The goal is to assist in early disease detection by leveraging computer vision and deep learning techniques for medical image analysis.

## Problem Statement

Skin diseases are among the most common health conditions worldwide. Manual diagnosis can be time-consuming and requires expert knowledge. This project aims to automate skin disease classification using deep learning to support faster and more accurate diagnosis.

## Dataset

Dataset Used: HAM10000 (Human Against Machine with 10,000 Training Images)

The dataset contains dermoscopic images belonging to multiple skin lesion categories, including:

* Melanoma (MEL)
* Melanocytic Nevi (NV)
* Basal Cell Carcinoma (BCC)
* Actinic Keratoses (AKIEC)
* Benign Keratosis-like Lesions (BKL)
* Dermatofibroma (DF)
* Vascular Lesions (VASC)

## Technologies Used

* Python
* TensorFlow
* Keras
* OpenCV
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* Jupyter Notebook

## Project Workflow

### 1. Data Preprocessing

* Loaded and explored the HAM10000 dataset.
* Resized and normalized image data.
* Performed data cleaning and preparation.

### 2. Data Augmentation

* Applied image augmentation techniques.
* Improved model generalization and reduced overfitting.

### 3. CNN Model Development

* Designed and implemented a Convolutional Neural Network architecture.
* Extracted image features automatically using convolutional layers.
* Trained the model on labeled skin disease images.

### 4. Model Evaluation

* Evaluated performance using accuracy and loss metrics.
* Generated confusion matrix and classification reports.
* Analyzed model predictions and classification performance.

### 5. Visualization

* Visualized training and validation accuracy.
* Monitored loss curves to assess learning behavior.
* Displayed sample predictions for model interpretation.

## Key Features

✔ Medical Image Classification

✔ Deep Learning with CNN

✔ Image Preprocessing and Augmentation

✔ Automated Skin Disease Detection

✔ Performance Evaluation

✔ Visualization of Results

## Results

The CNN model successfully learned discriminative features from dermoscopic images and demonstrated strong classification performance on the HAM10000 dataset. The project highlights the effectiveness of deep learning techniques in healthcare and medical image analysis.

## Future Enhancements

* Implement Transfer Learning using ResNet50, EfficientNet, or MobileNet.
* Improve accuracy through hyperparameter tuning.
* Deploy the model as a web application.
* Develop a real-time skin disease detection system.

## Repository Structure

```text
skin-disease-classification.ipynb
README.md
dataset/
models/
results/
```

## Author

Mounika Paili

B.Tech CSE (AI & ML)

Sreenidhi Institute of Science and Technology

GitHub: https://github.com/Mounikapaili
