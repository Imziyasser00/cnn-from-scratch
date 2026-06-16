# CNN from Scratch — MNIST Digit Recognition

## What this is
A Convolutional Neural Network built **from scratch using only NumPy**.
No TensorFlow. No PyTorch. No sklearn. Just math.

## Architecture
Input (28×28×1) → Conv2D(8 filters, 3×3) → ReLU → MaxPool(2×2) → Flatten → Dense(10) → Softmax

## Results
- Training loss: 2.24 → 0.67 over 5 epochs
- Test accuracy: ~XX%

## Key concepts implemented by hand
- Forward & backward pass through Conv, Pool, Dense layers
- ReLU activation & Softmax output
- Cross-entropy loss
- Mini-batch SGD

## Stack
Python · NumPy · Matplotlib

