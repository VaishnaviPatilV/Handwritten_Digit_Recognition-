Handwritten Digit Recognition using CNN

 # Project Overview

This project implements Handwritten Digit Recognition using a Convolutional Neural Network (CNN).
The model is trained to recognize handwritten digits (0–9) from image data using deep learning techniques.

The dataset used is the MNIST dataset, provided here in CSV format.

📂 Files in This Repository
📁 Handwritten-Digit-Recognition
│
├── Handwritten Digit Recognition using CNN.ipynb
├── mnist_dataset.csv
└── README.md

# Dataset Description (mnist_dataset.csv)

Dataset Name: MNIST (CSV format)
Number of Samples: 70,000
Classes: Digits from 0 to 9
Features: Pixel values of images
Image Size: 28 × 28 (flattened into 784 columns)
Target Column: Digit label (0–9)
Each row represents a handwritten digit image.

# What is CNN?

A Convolutional Neural Network (CNN) is a deep learning model specially designed for:

Image classification
Pattern recognition
Computer vision tasks
CNNs automatically extract important features like edges, curves, and shapes from images.

# Libraries Used

The following Python libraries are used:

numpy
pandas
matplotlib
tensorflow
keras
scikit-learn

# Steps Performed in the Notebook

Importing required libraries
Loading the MNIST CSV dataset
Data preprocessing and normalization
Splitting data into training and testing sets
Reshaping data for CNN input
Building the CNN model
Compiling the model
Training the model
Evaluating model performance
Making predictions on test data
Visualizing predictions and accuracy

# CNN Model Architecture

The CNN model includes:

Convolutional layers
MaxPooling layers
Flatten layer
Fully connected (Dense) layers
Softmax output layer

# Results

The model achieves high accuracy on the test dataset
Successfully recognizes handwritten digits from 0 to 9


Open the notebook:

jupyter notebook "Handwritten Digit Recognition using CNN.ipynb"
Run all cells sequentially.

# Applications

Digit recognition systems
Optical Character Recognition (OCR)
Banking systems (cheque processing)
Postal code recognition
AI & Computer Vision projects


# Acknowledgements

MNIST Dataset
TensorFlow & Keras Documentation
