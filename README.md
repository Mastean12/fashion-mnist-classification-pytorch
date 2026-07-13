# Fashion MNIST Image Classification with PyTorch

## Project Overview

This project demonstrates the complete deep learning workflow using **PyTorch** by building a neural network to classify clothing images from the Fashion MNIST dataset.

The project serves as an introduction to deep learning concepts including neural networks, tensors, forward propagation, backpropagation, optimization, and model evaluation.

---

## Dataset

**Fashion MNIST**

- 70,000 grayscale images
- Image size: 28 × 28 pixels
- 10 clothing categories
- 60,000 training images
- 10,000 testing images

Classes include:

- T-shirt
- Trouser
- Pullover
- Dress
- Coat
- Sandal
- Shirt
- Sneaker
- Bag
- Ankle Boot

---

## Objectives

- Learn PyTorch fundamentals
- Build a fully connected neural network
- Train a deep learning model
- Evaluate classification performance
- Visualize predictions
- Save and reload trained models

---

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib

---

## Deep Learning Concepts Covered

- Tensors
- Dataset
- DataLoader
- Neural Networks
- nn.Module
- Forward Propagation
- Activation Functions (ReLU)
- Loss Functions
- CrossEntropyLoss
- Backpropagation
- Adam Optimizer
- Training Loop
- Model Evaluation
- Prediction
- Model Saving & Loading

---

## Neural Network Architecture

```
Input Layer (784)

↓

Hidden Layer (128)
ReLU

↓

Hidden Layer (64)
ReLU

↓

Output Layer (10 classes)
```

---

## Workflow

1. Load Fashion MNIST dataset
2. Normalize images
3. Create DataLoaders
4. Build Neural Network
5. Train the model
6. Evaluate on test data
7. Visualize predictions
8. Analyze misclassified images
9. Save trained model
10. Reload model for inference

---

## Model Performance

| Metric | Result |
|---------|---------|
| Test Accuracy | **88.44%** |

The model successfully classified approximately **8,844 out of every 10,000** test images.

---

## Sample Outputs

The project includes:

- Dataset visualization
- Random image samples
- Training loss curve
- Prediction visualization
- Misclassified image analysis

---

## Project Structure

```
fashion-mnist-classification-pytorch/

│
├── Fashion_MNIST_PyTorch.ipynb
├── fashion_mnist_model.pth
├── README.md
└── requirements.txt
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/yourusername/fashion-mnist-classification-pytorch.git
```

Install dependencies

```bash
pip install torch torchvision matplotlib numpy
```

Run the notebook

```bash
jupyter notebook
```

---

## Key Learning Outcomes

After completing this project, I gained practical experience with:

- Building neural networks using PyTorch
- Working with tensors and DataLoaders
- Training deep learning models
- Forward and backward propagation
- Optimizing models using Adam
- Evaluating classification models
- Saving and loading trained models
- Visualizing predictions and errors

---

## Future Improvements

- Convolutional Neural Networks (CNN)
- Batch Normalization
- Dropout Regularization
- Learning Rate Scheduling
- Transfer Learning
- Data Augmentation
- Hyperparameter Tuning

---

## Author

Stephen Mariga

Data Analyst | Machine Learning Engineer | AI Engineer

---

## License

This project is licensed under the MIT License.
