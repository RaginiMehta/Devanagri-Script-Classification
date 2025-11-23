# Handwritten Devanagari Digit Classification using Machine Learning

This repository contains an implementation of various machine learning models for the classification of handwritten digits in the Devanagari script. The models compared in this study include K-Nearest Neighbors (K-NN), Support Vector Machine (SVM), Convolutional Neural Network (CNN), VGG-16, GoogLeNet (Inception v1), and ResNet-50. The primary goal of this project is to determine the most accurate and efficient model for Devanagari numeral classification.

## Abstract

This work focuses on comparing the suitability of different machine learning models for the classification of handwritten digits in the Devanagari script. The models considered are:
- **K-Nearest Neighbors (K-NN)**
- **Support Vector Machine (SVM)**
- **Convolutional Neural Network (CNN)**
- **VGG-16**
- **GoogLeNet (Inception v1)**
- **ResNet-50**

GoogLeNet and ResNet-50 are deep, complex neural networks, known for their large number of hidden layers, and are generally used for complex image classification tasks. In this study, these models are evaluated on relatively simpler image data to assess their performance for digit classification. The motivation for this research stems from the growing demand in India for efficient and accurate digit classification systems, which are used in applications such as document scanning, ID card recognition, and the digitization of institutional records.

The main objective of this project is to determine the most accurate and efficient model for recognizing Devanagari digits. Surprisingly, a simple CNN model outperformed the more complex GoogLeNet and ResNet-50 models. The CNN model achieved an accuracy of **99.522%** and an F1 score of **0.9978**. The proposed CNN model also outperformed other CNN-based models considered for Devanagari numeral classification.

This project is an implementation of the research article:

**Title of the Paper:** *Performance Comparison of Machine Learning Models for Handwritten Devanagari Numerals Classification*  
**Authors:** AGASTYA GUMMARAJU, AJITHA K. B. SHENOY, AND SMITHA N. PAI  
**Published in:** IEEE Access, vol. 11, pp. 133363-133371, 2023  
**DOI:** [doi: 10.1109/ACCESS.2023.3336912](https://doi.org/10.1109/ACCESS.2023.3336912)  

The implementation aims to replicate and extend the methods described in the paper for classifying handwritten Devanagari digits using various machine learning models.

## Overview

This project explores the performance of multiple machine learning models in classifying handwritten digits in the Devanagari script, which is used in several Indian languages. The focus is on comparing the performance of traditional models like K-NN and SVM, with modern deep learning models such as CNN, GoogLeNet, and ResNet-50.

### Key Components:
- **Data Preprocessing**: The data is preprocessed to standardize and normalize the images before feeding them into the models.
- **Model Evaluation**: Each model is evaluated based on accuracy, precision, recall, and F1 score.
- **Confusion Matrix**: The confusion matrices for each model provide insights into classification performance, helping to identify areas where the model may struggle.

The project implementation is done in a Jupyter notebook, where the data loading, model training, and evaluation are all performed.

## Models Implemented

1. **K-Nearest Neighbors (K-NN)**: A traditional machine learning algorithm that classifies data based on the majority class of its nearest neighbors.
2. **Support Vector Machine (SVM)**: A classifier that finds the optimal hyperplane to separate different classes in the feature space.
3. **Convolutional Neural Network (CNN)**: A deep learning model specifically designed for image classification, which captures hierarchical patterns in images.
4. **VGG-16**: A deep convolutional neural network known for its simplicity and deep architecture. It uses small filters and is widely used in image classification tasks.
5. **GoogLeNet (Inception v1)**: A deep neural network designed for high-performance image classification tasks, using a unique architecture that includes inception modules.
6. **ResNet-50**: A deep residual network with 50 layers, designed to overcome vanishing gradient issues and enable the training of very deep neural networks.

## Results

Here is a summary of the performance of each model in terms of training and testing accuracy:

| Model                        | Training Accuracy (%) | Testing Accuracy (%) | Testing Accuracy (from the Paper) (%) |
|------------------------------|-----------------------|----------------------|---------------------------------------|
| K-Nearest Neighbors (K-NN)    | 99.3                  | 98.27                | 98.266                                |
| Support Vector Machine (SVM)  | 100                   | 99.30                | 99.266                                |
| Convolutional Neural Network (CNN) | 99.96            | 99.57                | 99.522                                |
| VGG-16                        | 97.75                 | 96.10                | 97.56                                 |
| ResNet-50                     | 80.82                 | 74.87                | 95.256                                |
| GoogLeNet (Inception v1)     | 85.86                 | 85.43                | 97.469                                |

## Confusion Matrices

Below are the confusion matrices for each model. They provide a detailed breakdown of the true positives, false positives, true negatives, and false negatives for each class in the classification task.

![K-NN Confusion Matrix](KNN.jpeg)  
*Confusion Matrix for K-NN*

![SVM Confusion Matrix](SVM.jpeg)  
*Confusion Matrix for SVM*

![CNN Confusion Matrix](CNN.jpeg)  
*Confusion Matrix for CNN*

![VGG-16 Confusion Matrix](VGG.jpeg)  
*Confusion Matrix for VGG-16*

![ResNet-50 Confusion Matrix](RESNET.jpeg)  
*Confusion Matrix for ResNet-50*

![GoogLeNet Confusion Matrix](GoogleNet.jpeg)  
*Confusion Matrix for GoogLeNet*

## Setup

To run this project, clone the repository and install the necessary dependencies:

```bash
git clone https://github.com/RaginiMehta/Devanagri-Script-Classification.git
cd Devanagari-Digit-Classification
pip install -r requirements.txt
