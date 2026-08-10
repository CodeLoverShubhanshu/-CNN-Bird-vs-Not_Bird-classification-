# 🐦 Bird vs Not Bird — CNN Image Classifier

A beginner-friendly **Convolutional Neural Network (CNN)** built from scratch using PyTorch to classify images as **Bird** or **Not Bird**.

## Project Overview

The goal of this project was to understand how a CNN works internally rather than using a pre-trained model.

### CNN Workflow


Input Image
     ↓
Resize + ToTensor
     ↓
Conv2D
     ↓
ReLU
     ↓
Max Pooling
     ↓
Conv2D
     ↓
ReLU
     ↓
Max Pooling
     ↓
Flatten
     ↓
Fully Connected Layer
     ↓
Sigmoid
     ↓
Bird / Not Bird


## Training Workflow


Prediction
    ↓
BCE Loss
    ↓
Backpropagation
    ↓
Gradient
    ↓
Adam Optimizer
    ↓
Weight Update


## Tech Stack

* Python
* PyTorch
* Torchvision
* PIL
* Jupyter Notebook

## Model Architecture

* Input: RGB image resized to `128 × 128`
* Conv2D: 3 → 16 filters
* ReLU
* Max Pooling
* Conv2D: 16 → 32 filters
* ReLU
* Max Pooling
* Flatten
* Fully Connected Layer
* Sigmoid output

## What I Learned

Through this project I learned:

* How convolution filters extract features
* Kernel and filter concepts
* ReLU activation
* Max pooling
* Feature extraction
* Flattening feature maps
* Fully connected layers
* Sigmoid for binary classification
* Binary Cross Entropy loss
* Backpropagation
* Gradients
* Learning rate
* Adam optimizer
* Training vs prediction
* Overfitting

## Important Note

This project uses a very small dataset and is intended primarily as a **CNN learning project**. The model can overfit such a small dataset and should not be considered a production-quality bird classifier.

## Future Improvements

* Increase the dataset size
* Add train/validation/test splits
* Add data augmentation
* Track accuracy and validation loss
* Add a confusion matrix
* Experiment with different CNN architectures
* Compare the model with transfer learning
