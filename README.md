# Fashion MNIST CNN

## Project Overview
This project implements a basic Convolutional Neural Network (CNN) for image classification using the Fashion MNIST dataset. The CNN was trained to classify grayscale clothing images into different categories.

The implementation includes:
- Convolution Layer
- ReLU Activation
- Max Pooling Layer
- Fully Connected Layer
- Forward and Backward Propagation
- CNN Training and Evaluation

---

## Dataset
The Fashion MNIST dataset contains:
- 70,000 grayscale images
- 10 clothing categories
- Image size: 28 × 28 pixels

Dataset Split:
- Training Images: 60,000
- Test Images: 10,000

---

## CNN Architecture

Input Image → Convolution → ReLU → MaxPooling → Flatten → Fully Connected → Softmax Output

---

## Technologies Used
- Python
- NumPy
- TensorFlow/Keras
- Matplotlib
- Google Colab

---

## Model Performance
- Epochs: 10
- Final Test Accuracy: 70.94%

The training loss gradually decreased during training, showing successful learning by the CNN model.

---

## How to Run

Install required libraries:

```bash
pip install numpy matplotlib tensorflow
```

Open the notebook and run all cells sequentially.

---

## Files Included
- fashion_mnist_cnn.ipynb
- README.md

---

## Conclusion
This project demonstrates the implementation of a CNN for image classification using the Fashion MNIST dataset. The model successfully learned image features and achieved 70.94% test accuracy.
