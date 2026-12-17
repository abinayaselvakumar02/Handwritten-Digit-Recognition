# Handwritten Digit Recognition with Neural Networks

## Project Overview

This project focuses on recognizing handwritten digits (0–9) using neural networks and the MNIST dataset.

Two models were developed and compared:
1. Simple Neural Network
2. Convolutional Neural Network (CNN)

The main objective is to identify handwritten digits accurately and compare the performance of both models.

## Dataset

The MNIST dataset was used for this project.

- Training images: 60,000
- Testing images: 10,000
- Image size: 28 × 28 pixels
- Image type: Grayscale
- Classes: Digits 0–9

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Google Colab

## Data Preprocessing

- Loaded the MNIST dataset using TensorFlow.
- Normalized pixel values from 0–255 to 0–1.
- Displayed ten sample handwritten digit images.
- Reshaped the images for CNN input.

## Model 1: Simple Neural Network

The first model contains:

- Flatten layer
- Dense layer with 128 neurons and ReLU activation
- Dense output layer with 10 neurons and Softmax activation

The model was trained for 5 epochs.

**Test Accuracy: 97.62%**

**Test Loss: 0.0769**

## Model 2: Convolutional Neural Network (CNN)

The second model contains:

- Conv2D layer with 32 filters
- MaxPooling2D layer
- Conv2D layer with 64 filters
- MaxPooling2D layer
- Flatten layer
- Dense layer with 128 neurons
- Output layer with 10 neurons

The CNN was trained for 5 epochs.

**Test Accuracy: 99.02%**

**Test Loss: 0.0293**

## Model Comparison

| Model | Test Accuracy |
|---|---:|
| Simple Neural Network | 97.62% |
| CNN | 99.02% |

**Better Model: CNN**

The CNN achieved an improvement of **1.40 percentage points** over the Simple Neural Network.

## Visualizations

The project includes:

- Ten sample MNIST images with labels.
- Simple Neural Network training and validation accuracy graph.
- Simple Neural Network training and validation loss graph.
- CNN training and validation accuracy graph.
- CNN training and validation loss graph.
- Test accuracy comparison graph.
- Five incorrectly predicted digit images.

## Overfitting Analysis

Overfitting occurs when a model performs well on training data but poorly on unseen data.

Both models showed good training and validation performance. The CNN showed a small fluctuation in validation accuracy, but there was no strong evidence of overfitting during the five training epochs.

## Incorrect Predictions

The CNN made 98 incorrect predictions out of 10,000 test images.

Five examples:

| Actual Digit | Predicted Digit |
|---|---|
| 3 | 5 |
| 3 | 5 |
| 7 | 8 |
| 8 | 2 |
| 1 | 8 |

These errors may occur because handwritten digits can have different writing styles and similar shapes.

## How to Run

1. Open Google Colab.
2. Upload the notebook `Handwritten_Digit_Recognition.ipynb`.
3. Run all cells in order.
4. The models will train and display their evaluation results and graphs.

## Conclusion

The project successfully demonstrates handwritten digit recognition using neural networks.

The CNN achieved 99.02% test accuracy, outperforming the Simple Neural Network, which achieved 97.62%.

Therefore, the CNN was the better-performing model for this task.
